# If I Had Invested - Crypto Investment Simulator (https://ifihadinvested.io/)

> A WordPress plugin that answers the question every crypto spectator asks: *"What would my investment be worth today if I had bought X on Y date?"*

Built as a custom Elementor widget suite on top of the CoinGecko API, with a full compliance stack (Google Consent Mode V2 + CookieYes CMP + GTM) layered on top.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Backend API Integration](#backend-api-integration)
- [Investment Calculation Logic](#investment-calculation-logic)
- [Frontend & UX](#frontend--ux)
- [Advanced Tracking & GDPR Compliance](#advanced-tracking--gdpr-compliance)
- [Plugin Structure Summary](#plugin-structure-summary)

---

## Project Overview

**IfIHadInvested** is a custom WordPress plugin that simulates the outcome of a hypothetical past cryptocurrency investment. A user selects a coin, picks a historical date, enters an amount in USD, and the tool returns:

- The **current value** of that investment today
- The **absolute profit or loss** in dollars
- The **percentage return** over the period

The plugin is architected as a set of custom Elementor widgets, registered against the Elementor widget manager, and backed by a WordPress AJAX API layer that communicates with CoinGecko.

---

## Architecture

The plugin follows a clean separation of concerns using PHP namespaces and the WordPress hook system.

```text
ifihadinvested/
├── ifihadinvested.php                     # Singleton bootstrapper, defines constants
├── includes/
│   ├── ajax.php                          # All AJAX handlers (calculator + email capture)
│   ├── assets-manager.php                # Script/style enqueue & wp_localize_script
│   ├── cpt.php                           # Custom Post Types (ifd_contact for leads)
│   ├── header-footer-builder.php         # Elementor-powered header/footer override
│   └── themes/
│       └── class-hello-elementor.php     # Hello Elementor theme integration
├── widgets/
│   ├── crypto-calculator.php             # Main calculator Elementor widget
│   ├── crypto-dashboard-widget.php       # Market overview widget
│   ├── crypto-slider.php                 # Swiper-based trending coins slider
│   └── ...
└── assets/
    ├── js/frontend.js                    # jQuery: AJAX calls, animation, UX
    └── js/crypto-slider.js               # Swiper initialization
```


The plugin bootstraps through a singleton, ensuring it is instantiated only once regardless of how many times the init function is called:

```php
// ifihadinvested.php
define('COINGECKO_DEMO_API_KEY', 'CG-...');

final class IFD_MAIN {
    private static $instance;

    private function __construct() {
        add_action('plugins_loaded', [$this, 'init_plugin']);
    }

    public function init_plugin() {
        new Ifihadinvested\Includes\AssetsManager();
        new Ifihadinvested\Widgets\Init_Widgets();
        new Ifihadinvested\Includes\Mobile_Menu();
        new Ifihadinvested\Includes\IFD_Header_Footer_Builder();
    }

    public static function instance() {
        if (!isset(self::$instance)) {
            self::$instance = new IFD_MAIN();
            self::$instance->includes();
        }
        return self::$instance;
    }
}
```
Using `plugins_loaded` ensures all dependencies (especially Elementor) are available before any class is instantiated.

## Backend API Integration

All external API communication happens server-side in `includes/ajax.php`, using WordPress's native HTTP API `(wp_remote_get)`. This keeps the API key off the client and allows WordPress's transport layer to handle SSL, redirects, and timeouts correctly.

### AJAX Endpoint Registration
Both actions are registered for authenticated and non-authenticated users. The calculator is a public-facing tool, no login is required.

```php
// includes/ajax.php
add_action('wp_ajax_cic_get_crypto_data',        [$this, 'cic_get_crypto_data']);
add_action('wp_ajax_nopriv_cic_get_crypto_data', [$this, 'cic_get_crypto_data']);
```

### Input Validation & Sanitization

All user input is sanitized before touching any logic:

```php
$crypto = sanitize_text_field($_POST['crypto']) ?? '';
$date   = sanitize_text_field($_POST['date'])   ?? '';  // dd-mm-yyyy
$amount = floatval($_POST['amount']);

if (!$crypto || !$date || $amount <= 0) {
    wp_send_json_error();
}
```

`floatval()` is used for the amount rather than `sanitize_text_field()` because it guarantees a numeric type, no string-to-float injection path exists.

### Two-Stage CoinGecko API Call

> The handler makes two separate CoinGecko requests, each with its own caching TTL justified by the nature of the data.

#### Stage 1: Historical Price (cached 24 hours)

Past prices never change, so a 24-hour cache is safe and avoids redundant API quota consumption:

```php
$history_key = "cic_{$crypto}_{$date}_price_usd";
$price_then  = get_transient($history_key);

if ($price_then === false) {
    $history_url = "https://api.coingecko.com/api/v3/coins/{$crypto}/history"
                 . "?date={$date}&x_cg_demo_api_key=" . COINGECKO_DEMO_API_KEY;

    $history_response = wp_remote_get($history_url, ['timeout' => 15]);

    if (is_wp_error($history_response)) {
        wp_send_json_error(['message' => 'Data fetching maximum reached']);
    }

    $history_data = json_decode(wp_remote_retrieve_body($history_response), true);

    if (isset($history_data['market_data']['current_price']['usd'])
        && $history_data['market_data']['current_price']['usd'] > 0
    ) {
        $price_then = $history_data['market_data']['current_price']['usd'];
        set_transient($history_key, $price_then, DAY_IN_SECONDS);
    } else {
        wp_send_json_error(['message' => 'Data fetching maximum reached']);
    }
}
```

#### Stage 2: Current Price (cached 5 minutes)

Current market prices fluctuate constantly. A 5-minute TTL balances freshness against API rate limits:

```php
$current_key = "cic_{$crypto}_current_price_usd";
$price_now   = get_transient($current_key);

if ($price_now === false) {
    $current_url = "https://api.coingecko.com/api/v3/simple/price"
                 . "?ids={$crypto}&vs_currencies=usd&x_cg_demo_api_key=" . COINGECKO_DEMO_API_KEY;

    $current_response = wp_remote_get($current_url, ['timeout' => 15]);
    $current_data     = json_decode(wp_remote_retrieve_body($current_response), true);

    if (isset($current_data[$crypto]['usd']) && $current_data[$crypto]['usd'] > 0) {
        $price_now = $current_data[$crypto]['usd'];
        set_transient($current_key, $price_now, 5 * MINUTE_IN_SECONDS);
    } else {
        wp_send_json_error(['message' => 'Data fetching maximum reached.']);
    }
}
```

WordPress Transients use the object cache or the database as a fallback, no extra infrastructure required. The `is_wp_error()` check catches network failures cleanly without crashing.

### Coin List Population (Server-Side, Cached)

The cryptocurrency dropdown is populated server-side inside the Elementor widget's `render()` method. The top-100 coins by market cap are fetched once per day and passed to the frontend via `json_encode`:

```php
// widgets/crypto-calculator.php
$crypto_list = get_transient('cached_crypto_list');

if (!$crypto_list) {
    $response = wp_remote_get(
        'https://api.coingecko.com/api/v3/coins/markets'
        . '?vs_currency=usd&order=market_cap_desc&per_page=100&page=1&sparkline=false'
        . '&x_cg_demo_api_key=' . COINGECKO_DEMO_API_KEY
    );

    if (!is_wp_error($response) && wp_remote_retrieve_response_code($response) === 200) {
        $crypto_list = json_decode(wp_remote_retrieve_body($response), true);
        set_transient('cached_crypto_list', $crypto_list, DAY_IN_SECONDS);
    } else {
        $crypto_list = [];
    }
}
```

This list is injected into a `<script>` block and used by Select2 to render a searchable dropdown with coin logos:

```php
const cryptoList = <?php echo json_encode($crypto_list); ?>;

$.each(cryptoList, function(index, coin) {
    var option = new Option(
        `${coin.name} (${coin.symbol.toUpperCase()})`,
        coin.id, false, false
    );
    $(option).attr("data-icon", coin.image);
    cryptoSelect.append(option);
});

cryptoSelect.select2({
    templateResult: formatCrypto,
    templateSelection: formatCrypto,
    allowClear: true,
    placeholder: "Select a cryptocurrency"
});
```

## Investment Calculation Logic

Once both price points are retrieved, the calculation is performed entirely server-side in PHP before any data reaches the client:

```php
// includes/ajax.php
$current_value     = $amount * ($price_now / $price_then);
$profit_loss       = $current_value - $amount;
$percentage_change = ($profit_loss / $amount) * 100;

wp_send_json_success([
    'amount'            => $amount,
    'price_now'         => $price_now,
    'price_then'        => $price_then,
    'current_value'     => $current_value,
    'profit_loss'       => $profit_loss,
    'percentage_change' => $percentage_change,
    'crypto'            => ucfirst($crypto),
]);
```

The formula amount × (price_now / price_then) is a proportional scaling. If you invested $1,000 when Bitcoin was $10,000 and it is now $60,000, you would have bought 0.1 BTC, and its current value is 1000 × (60000 / 10000) = $6,000.

### Frontend Result Animation

The JSON payload is received by the jQuery AJAX handler in `frontend.js` and displayed using a custom animated counter that eases numbers from 0 to their final value:

```php
// assets/js/frontend.js
$("#calculateBtn").on("click", function () {
    var crypto        = $("#cryptocurrency").val();
    var dateInput     = $("#investmentDate").val();
    var dateParts     = dateInput.split("-");
    var formattedDate = dateParts[2] + "-" + dateParts[1] + "-" + dateParts[0]; // dd-mm-yyyy
    var amount        = parseFloat($("#investmentAmount").val());

    $.ajax({
        url:      ajax_helper.ajaxurl,
        type:     "POST",
        dataType: "json",
        data: {
            action: "cic_get_crypto_data",
            crypto: crypto,
            date:   formattedDate,
            amount: amount,
        },
        success: function (response) {
            const data = response.data;
            $("#resultsSection").slideDown(400);

            // Animated current value
            animateCounter($("#CurrentValue"), 0, data.current_value, 1000, "$", "", 2);

            // Animated profit with dynamic sign prefix
            let profitPrefix = data.profit_loss > 0 ? "+$" : "-$";
            animateCounter($("#Profit"), 0, Math.abs(data.profit_loss), 1200, profitPrefix, "", 2);

            // Animated percentage return with color coding
            animateCounter($("#Return"), 0, data.percentage_change, 1500, "", "%", 2);
            $("#Return").css("color", data.profit_loss >= 0 ? "#3dff97" : "#f50e0e");
        }
    });
});
```

Color-coding (`#3dff97` green for gains, `#f50e0e` red for losses) is applied dynamically based on the sign of `profit_loss`, giving immediate visual feedback without any CSS class toggling.

## Frontend & UX

### Date Constraints (PHP-generated)
The date picker's `min` and `max` attributes are generated server-side, preventing the user from selecting today (no historical data exists yet) or a date more than one year ago (Demo API tier limit):

```php
// widgets/crypto-calculator.php
$max_date     = date('Y-m-d', strtotime('-1 day'));
$min_date     = date('Y-m-d', strtotime('-1 year'));
$default_date = date('Y-m-d', strtotime('-1 month'));

<input type="date" id="investmentDate"
    min="<?= esc_attr($min_date); ?>"
    max="<?= esc_attr($max_date); ?>"
    value="<?= esc_attr($default_date); ?>" />
```

### AJAX Nonce Security
A WordPress nonce is generated server-side and passed to JavaScript via `wp_localize_script`, protecting the AJAX endpoints from CSRF:

```php
// includes/assets-manager.php
wp_localize_script('public', 'ajax_helper', [
    'security' => wp_create_nonce('gt_nonce'),
    'ajaxurl'  => admin_url('admin-ajax.php'),
]);
```

### Debounced Email Submission
The lead capture form uses a debounce wrapper to prevent multiple rapid submissions on slow connections:

```php
const debouncedSubmit = debounce(function () {
    $.ajax({
        url:  ajax_helper.ajaxurl,
        type: "POST",
        data: {
            action: "insert_email_contact",
            email:  email,
            nonce:  ajax_helper.security,
        },
        // ...
    });
}, 500);
```

## Advanced Tracking & GDPR Compliance
The tracking stack is built in three layers that must fire in the correct order to be legally compliant under GDPR. Execution order is not a configuration detail, it is the compliance guarantee.

### Layer 1: Consent Mode V2 Defaults (CookieYes CMP)
The CookieYes plugin handles the most critical step: setting all consent signals to denied before GTM loads. This is handled by the plugin's gcm.js, which fires synchronously in `<head>` before any other tracking script:

```php
// cookie-law-info/lite/frontend/js/gcm.js

// Initialize the dataLayer before the GTM snippet
window[dataLayerName] = window[dataLayerName] || [];
function gtag() {
    window[dataLayerName].push(arguments);
}

// Set metadata flags
gtag("set", "ads_data_redaction", !!data.ads_data_redaction);
gtag("set", "url_passthrough",    !!data.url_passthrough);
gtag("set", "developer_id.dY2Q2ZW", true); // CookieYes developer ID

// Default-deny all consent signals before user interaction
gtag("consent", "default", {
    ad_storage:              "denied",
    analytics_storage:       "denied",
    functionality_storage:   "denied",
    personalization_storage: "denied",
    security_storage:        "granted", // necessary for the site to function
    ad_user_data:            "denied",
    ad_personalization:      "denied"
});
```

This is the full `Google Consent Mode V2` implementation: Google's tags load in a cookieless, non-personalized mode until the user explicitly grants consent. The `wait_for_update` parameter tells GTM to pause and wait for the CMP's consent signal for a configurable number of milliseconds, eliminating the race condition between the banner rendering and the first tag firing.

Consent states are also configurable per-region `(consentRegionData.region)`, allowing stricter defaults for EEA/UK users versus permissive defaults elsewhere, a pattern required for multi-jurisdiction compliance.

### Layer 2: Google Tag Manager
GTM is injected via the WP Headers and Footers plugin, which stores the container snippet in the WordPress database and outputs it on the `wp_head` / `wp_body_open` hooks. This approach keeps the GTM container ID editable from the WordPress admin without touching template files.

GTM acts as the orchestration layer: it reads the consent signals set by CookieYes and fires Google Analytics 4 tags, ad conversion tags, and custom event tags only when the corresponding consent category is granted.

### Layer 3: Custom dataLayer Events
Custom behavioral events are pushed to the dataLayer on each successful simulation, enabling granular analytics beyond pageviews:

```php
// assets/js/frontend.js — inside the $.ajax success callback
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
    event:             'calculate_investment',
    crypto_selected:   crypto,
    investment_amount: amount,
    investment_date:   dateInput,
});
```

GTM picks up this event via a Custom Event trigger and routes it to GA4 as a custom event with associated parameters, enabling funnel analysis, popular-coin reporting, and cohort segmentation entirely within the GTM/GA4 interface, without further code changes.

### Consent Signal Flow (End-to-End)

Browser loads <head>
    └─► CookieYes gcm.js fires synchronously
           └─► gtag("consent", "default", { all: "denied" })
    └─► GTM container loads (reads denied defaults)
           └─► GA4 tag fires in cookieless / redacted mode
    └─► CookieYes banner renders
           └─► User clicks "Accept All"
                  └─► gtag("consent", "update", { all: "granted" })
                         └─► GTM re-fires tags with full consent
                                └─► GA4 full measurement resumes

### Lead Capture & Email Automation
Submitted emails are stored as a private custom post type (`ifd_contact`, `public: false`) in WordPress, completely invisible on the frontend and blocked from search engine indexing via X-Robots-Tag: noindex, nofollow. A confirmation email is dispatched via `wp_mail()` using configurable templates with dynamic placeholders (`{user_email}`, `{site_name}`, `{current_date}`), managed from a dedicated Settings page under WordPress → Settings → IfIHadInvested Settings.

## Plugin Structure Summary

| File                               | Responsibility                                              |
|------------------------------------|-------------------------------------------------------------|
| `ifihadinvested.php`               | Singleton bootstrap, constant definitions                   |
| `includes/ajax.php`                | CoinGecko API calls, caching, investment math, email AJAX  |
| `includes/assets-manager.php`      | Script/style registration + `wp_localize_script`           |
| `includes/cpt.php`                 | `ifd_contact` CPT for private lead storage                 |
| `includes/header-footer-builder.php` | Elementor-driven header/footer template system           |
| `widgets/crypto-calculator.php`    | Main calculator Elementor widget                           |
| `widgets/crypto-dashboard-widget.php` | Market overview (market cap, volume, trending)         |
| `widgets/crypto-slider.php`        | Swiper.js-powered investment scenario slider               |
| `assets/js/frontend.js`            | AJAX orchestration, animations, UX interactions            |
| `assets/js/crypto-slider.js`       | Swiper initialization with Elementor lifecycle hooks       |
