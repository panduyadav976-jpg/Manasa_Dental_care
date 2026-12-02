# Manasa_Dental_care
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />

  <!-- =====================================================================
       SEO METADATA & OPEN GRAPH TAGS
       ===================================================================== -->
  <title>Manasa Dental Care (మానస డెంటల్ కేర్) | Best Dental Clinic in Moosapet, Hyderabad</title>
  <meta name="description" content="Manasa Dental Care (మానస డెంటల్ కేర్) in Moosapet, Hyderabad offers gentle, patient-friendly dental treatments including Root Canal, Dental Implants, Braces, Cleaning, and Kids Dentistry. Rated 4.9/5 on Google." />
  <meta name="keywords" content="Dentist in Moosapet, Dental Clinic in Moosapet, Dental Clinic near HITEC City, Best Dentist in Hyderabad, Manasa Dental Care, మానస డెంటల్ కేర్" />
  <meta name="author" content="Manasa Dental Care" />
  <meta name="robots" content="index, follow" />

  <!-- Open Graph / Social Sharing -->
  <meta property="og:type" content="website" />
  <meta property="og:title" content="Manasa Dental Care (మానస డెంటల్ కేర్) – Moosapet, Hyderabad" />
  <meta property="og:description" content="Gentle, affordable dental care at Moosapet X Road, towards HITEC City, Hyderabad. Rated 4.9/5 across 186 Google reviews." />
  <meta property="og:locale" content="en_IN" />

  <!-- Google Fonts: Poppins (Headings) & Inter (Body) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Poppins:wght@500;600;700&display=swap" rel="stylesheet" />

  <!-- =====================================================================
       STRUCTURED DATA (JSON-LD LocalBusiness / Dentist Schema)
       Only verified clinic facts are included below.
       ===================================================================== -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Dentist",
    "name": "Manasa Dental Care",
    "alternateName": "మానస డెంటల్ కేర్",
    "telephone": "+91-8106128672",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "1st Floor, Shop No. 14, Thummu Murali Patel Complex, 12-5-48, Moosapet X Road, Towards HITEC City",
      "addressLocality": "Hyderabad",
      "addressRegion": "Telangana",
      "postalCode": "500018",
      "addressCountry": "IN"
    },
    "geo": {
      "@type": "GeoCoordinates",
      "latitude": 17.4685,
      "longitude": 78.4234
    },
    "openingHoursSpecification": [
      {
        "@type": "OpeningHoursSpecification",
        "opens": "10:00"
      }
    ],
    "aggregateRating": {
      "@type": "AggregateRating",
      "ratingValue": "4.9",
      "bestRating": "5",
      "reviewCount": "186"
    }
  }
  </script>

  <style>
    /* =====================================================================
       1. DESIGN SYSTEM & CSS CUSTOM PROPERTIES
       ===================================================================== */
    :root {
      --primary: #087F8C;
      --primary-dark: #06636E;
      --secondary: #DDF4F3;
      --bg-white: #FFFFFF;
      --bg-light-blue: #EFF8FC;
      --text-navy: #183344;
      --text-muted: #4A6475;
      --accent: #46B8C5;
      --whatsapp: #1FA855;
      --whatsapp-dark: #188B45;
      --border-light: #D5E8EE;
      --warning-bg: #FFF9E6;
      --warning-border: #F2D06B;
      --warning-text: #6E5200;
      --error: #D93025;

      --font-heading: 'Poppins', -apple-system, BlinkMacSystemFont, sans-serif;
      --font-body: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;

      --radius-sm: 10px;
      --radius-md: 16px;
      --radius-lg: 24px;
      --radius-full: 9999px;

      --shadow-xs: 0 2px 8px rgba(24, 51, 68, 0.05);
      --shadow-sm: 0 6px 20px rgba(24, 51, 68, 0.07);
      --shadow-md: 0 12px 32px rgba(8, 127, 140, 0.12);
      --shadow-lg: 0 20px 44px rgba(24, 51, 68, 0.14);

      --container-max: 1180px;
      --header-height: 76px;
      --transition: all 0.28s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    /* =====================================================================
       2. RESET & BASE STYLES
       ===================================================================== */
    *,
    *::before,
    *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      scroll-padding-top: calc(var(--header-height) + 16px);
      font-size: 16px;
    }

    body {
      font-family: var(--font-body);
      color: var(--text-navy);
      background-color: var(--bg-white);
      line-height: 1.65;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
      padding-bottom: 64px; /* Space for mobile sticky call bar */
    }

    @media (min-width: 768px) {
      body {
        padding-bottom: 0;
      }
    }

    h1, h2, h3, h4 {
      font-family: var(--font-heading);
      color: var(--text-navy);
      line-height: 1.25;
      font-weight: 600;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    img, svg {
      display: block;
      max-width: 100%;
    }

    button, input, select {
      font-family: inherit;
    }

    .container {
      width: 100%;
      max-width: var(--container-max);
      margin: 0 auto;
      padding: 0 20px;
    }

    .section {
      padding: 72px 0;
    }

    @media (min-width: 992px) {
      .section {
        padding: 96px 0;
      }
    }

    .section-alt {
      background-color: var(--bg-light-blue);
    }

    .section-header {
      text-align: center;
      max-width: 680px;
      margin: 0 auto 48px;
    }

    .section-eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background-color: var(--secondary);
      color: var(--primary);
      font-family: var(--font-heading);
      font-size: 0.8125rem;
      font-weight: 600;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      padding: 6px 14px;
      border-radius: var(--radius-full);
      margin-bottom: 12px;
    }

    .section-title {
      font-size: clamp(1.75rem, 3.2vw, 2.4rem);
      margin-bottom: 14px;
    }

    .section-subtitle {
      color: var(--text-muted);
      font-size: 1.025rem;
    }

    /* =====================================================================
       3. BUTTONS & INTERACTIVE CONTROLS
       ===================================================================== */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 9px;
      font-family: var(--font-heading);
      font-weight: 600;
      font-size: 0.95rem;
      padding: 13px 24px;
      border-radius: var(--radius-full);
      border: 2px solid transparent;
      cursor: pointer;
      transition: var(--transition);
      text-align: center;
      min-height: 48px;
    }

    .btn svg {
      width: 19px;
      height: 19px;
      flex-shrink: 0;
      transition: transform 0.25s ease;
    }

    .btn:hover svg {
      transform: translateX(2px) scale(1.04);
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--primary) 0%, #0A95A4 100%);
      color: var(--bg-white);
      box-shadow: 0 8px 20px rgba(8, 127, 140, 0.24);
      position: relative;
      overflow: hidden;
    }

    /* Subtle light-sheen sweep on primary CTA hover */
    .btn-primary::after {
      content: "";
      position: absolute;
      top: 0;
      left: -120%;
      width: 70%;
      height: 100%;
      background: linear-gradient(
        110deg,
        transparent 0%,
        rgba(255, 255, 255, 0.28) 50%,
        transparent 100%
      );
      transform: skewX(-20deg);
      transition: left 0.65s ease;
      pointer-events: none;
    }

    .btn-primary:hover::after,
    .btn-primary:focus-visible::after {
      left: 150%;
    }

    .btn-primary:hover,
    .btn-primary:focus-visible {
      background: linear-gradient(135deg, var(--primary-dark) 0%, var(--primary) 100%);
      transform: translateY(-2px);
      box-shadow: 0 12px 24px rgba(8, 127, 140, 0.32);
    }

    .btn-secondary {
      background-color: var(--bg-white);
      color: var(--primary);
      border-color: var(--primary);
    }

    .btn-secondary:hover,
    .btn-secondary:focus-visible {
      background-color: var(--secondary);
      transform: translateY(-2px);
    }

    .btn-whatsapp {
      background-color: var(--whatsapp);
      color: var(--bg-white);
      box-shadow: 0 8px 20px rgba(31, 168, 85, 0.25);
    }

    .btn-whatsapp:hover,
    .btn-whatsapp:focus-visible {
      background-color: var(--whatsapp-dark);
      transform: translateY(-2px);
      box-shadow: 0 12px 24px rgba(31, 168, 85, 0.34);
    }

    .btn-sm {
      padding: 10px 18px;
      font-size: 0.875rem;
      min-height: 42px;
    }

    /* =====================================================================
       4. A. STICKY NAVIGATION HEADER
       ===================================================================== */
    .site-header {
      position: sticky;
      top: 0;
      z-index: 1000;
      background-color: rgba(255, 255, 255, 0.95);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border-light);
      height: var(--header-height);
      transition: box-shadow 0.25s ease;
    }

    .site-header.scrolled {
      box-shadow: var(--shadow-sm);
    }

    .header-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 100%;
      gap: 16px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      min-width: 0;
    }

    .brand-icon {
      width: 44px;
      height: 44px;
      border-radius: 12px;
      background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
      color: var(--bg-white);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      box-shadow: 0 4px 12px rgba(8, 127, 140, 0.22);
    }

    .brand-text {
      display: flex;
      flex-direction: column;
      line-height: 1.2;
    }

    .brand-name {
      font-family: var(--font-heading);
      font-weight: 700;
      font-size: 1.05rem;
      color: var(--text-navy);
      white-space: nowrap;
    }

    .brand-telugu {
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--primary);
      margin-top: 2px;
    }

    @media (min-width: 480px) {
      .brand-name {
        font-size: 1.18rem;
      }
      .brand-telugu {
        font-size: 0.88rem;
      }
    }

    .nav-desktop {
      display: none;
      align-items: center;
      gap: 28px;
    }

    .nav-link {
      font-family: var(--font-heading);
      font-size: 0.93rem;
      font-weight: 500;
      color: var(--text-navy);
      position: relative;
      padding: 6px 0;
      transition: color 0.2s ease;
    }

    .nav-link::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: 0;
      width: 0;
      height: 2px;
      background-color: var(--primary);
      border-radius: 2px;
      transition: width 0.25s ease;
    }

    .nav-link:hover,
    .nav-link.active {
      color: var(--primary);
    }

    .nav-link:hover::after,
    .nav-link.active::after {
      width: 100%;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .header-call-desktop {
      display: none;
    }

    @media (min-width: 960px) {
      .nav-desktop {
        display: flex;
      }
      .header-call-desktop {
        display: inline-flex;
      }
      .hamburger-btn {
        display: none !important;
      }
    }

    .hamburger-btn {
      width: 44px;
      height: 44px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-light);
      background-color: var(--bg-white);
      color: var(--text-navy);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: var(--transition);
    }

    .hamburger-btn:hover {
      background-color: var(--secondary);
      color: var(--primary);
    }

    /* Mobile Navigation Drawer */
    .mobile-menu {
      position: fixed;
      top: var(--header-height);
      left: 0;
      right: 0;
      background-color: var(--bg-white);
      border-bottom: 1px solid var(--border-light);
      box-shadow: var(--shadow-lg);
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      transform: translateY(-120%);
      opacity: 0;
      visibility: hidden;
      transition: transform 0.3s ease, opacity 0.25s ease, visibility 0.25s ease;
      z-index: 999;
    }

    .mobile-menu.open {
      transform: translateY(0);
      opacity: 1;
      visibility: visible;
    }

    .mobile-nav-link {
      font-family: var(--font-heading);
      font-weight: 500;
      font-size: 1rem;
      padding: 12px 16px;
      border-radius: var(--radius-sm);
      color: var(--text-navy);
      transition: background-color 0.2s ease, color 0.2s ease;
    }

    .mobile-nav-link:hover {
      background-color: var(--secondary);
      color: var(--primary);
    }

    .mobile-menu-cta {
      margin-top: 8px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    /* =====================================================================
       5. B. HERO SECTION
       ===================================================================== */
    .hero {
      background: linear-gradient(180deg, var(--bg-light-blue) 0%, var(--bg-white) 100%);
      padding: 48px 0 72px;
      position: relative;
      overflow: hidden;
    }

    @media (min-width: 992px) {
      .hero {
        padding: 76px 0 92px;
      }
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 40px;
      align-items: center;
      position: relative;
      z-index: 2;
    }

    @media (min-width: 992px) {
      .hero-grid {
        grid-template-columns: 1.12fr 0.88fr;
        gap: 52px;
      }
    }

    .hero-badges-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      margin-bottom: 20px;
    }

    .google-badge {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      background-color: var(--bg-white);
      border: 1px solid var(--border-light);
      padding: 8px 16px;
      border-radius: var(--radius-full);
      box-shadow: var(--shadow-xs);
    }

    .hero-live-pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background-color: var(--secondary);
      border: 1px solid rgba(8, 127, 140, 0.16);
      color: var(--primary-dark);
      font-size: 0.82rem;
      font-weight: 600;
      padding: 8px 14px;
      border-radius: var(--radius-full);
    }

    .google-stars {
      color: #F4B400;
      font-size: 0.95rem;
      letter-spacing: 1px;
      font-weight: 700;
    }

    .google-rating-text {
      font-size: 0.875rem;
      font-weight: 600;
      color: var(--text-navy);
    }

    .google-rating-text span {
      color: var(--text-muted);
      font-weight: 400;
    }

    .hero-title {
      font-size: clamp(2rem, 4.4vw, 3.15rem);
      font-weight: 700;
      color: var(--text-navy);
      margin-bottom: 18px;
      letter-spacing: -0.015em;
    }

    .hero-highlight {
      color: var(--primary);
      position: relative;
      display: inline-block;
    }

    .hero-highlight-curve {
      position: absolute;
      left: 0;
      bottom: -4px;
      width: 100%;
      height: 10px;
      overflow: visible;
      pointer-events: none;
    }

    .hero-highlight-curve path {
      stroke: var(--accent);
      stroke-width: 3.5;
      stroke-linecap: round;
      fill: none;
      stroke-dasharray: 220;
      stroke-dashoffset: 220;
      animation: drawUnderline 0.95s cubic-bezier(0.22, 1, 0.36, 1) 0.45s forwards;
    }

    @media (min-width: 992px) {
      .hero-grid {
        grid-template-columns: 1.12fr 0.88fr;
        gap: 52px;
      }
    }

    .google-badge {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      background-color: var(--bg-white);
      border: 1px solid var(--border-light);
      padding: 8px 16px;
      border-radius: var(--radius-full);
      box-shadow: var(--shadow-xs);
      margin-bottom: 20px;
    }

    .google-stars {
      color: #F4B400;
      font-size: 0.95rem;
      letter-spacing: 1px;
      font-weight: 700;
    }

    .google-rating-text {
      font-size: 0.875rem;
      font-weight: 600;
      color: var(--text-navy);
    }

    .google-rating-text span {
      color: var(--text-muted);
      font-weight: 400;
    }

    .hero-title {
      font-size: clamp(2rem, 4.4vw, 3.15rem);
      font-weight: 700;
      color: var(--text-navy);
      margin-bottom: 18px;
      letter-spacing: -0.015em;
    }

    .hero-title span {
      color: var(--primary);
    }

    .hero-subtitle {
      font-size: clamp(1.02rem, 1.8vw, 1.15rem);
      color: var(--text-muted);
      margin-bottom: 28px;
      max-width: 560px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      margin-bottom: 32px;
    }

    .hero-actions .btn {
      flex: 1 1 190px;
    }

    @media (min-width: 540px) {
      .hero-actions .btn {
        flex: 0 0 auto;
      }
    }

    .trust-strip {
      display: grid;
      grid-template-columns: 1fr;
      gap: 12px;
      padding-top: 24px;
      border-top: 1px solid var(--border-light);
    }

    @media (min-width: 560px) {
      .trust-strip {
        grid-template-columns: repeat(3, 1fr);
        gap: 16px;
      }
    }

    .trust-item {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 0.875rem;
      font-weight: 500;
      color: var(--text-navy);
    }

    .trust-icon {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background-color: var(--secondary);
      color: var(--primary);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    /* Hero Visual Frame */
    .hero-visual-wrap {
      position: relative;
    }

    .hero-ambient-blob {
      position: absolute;
      inset: -18px;
      border-radius: 36px;
      background: radial-gradient(
        circle at 50% 45%,
        rgba(70, 184, 197, 0.24) 0%,
        rgba(8, 127, 140, 0.08) 48%,
        transparent 72%
      );
      filter: blur(18px);
      z-index: 0;
      pointer-events: none;
      animation: ambientBreathe 6.5s ease-in-out infinite;
    }

    .hero-visual-card {
      background: linear-gradient(145deg, var(--secondary) 0%, #E7F7FA 100%);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-lg);
      padding: 20px;
      box-shadow: var(--shadow-md);
      position: relative;
      z-index: 1;
    }

    .hero-illustration-box {
      background-color: var(--bg-white);
      border-radius: var(--radius-md);
      overflow: hidden;
      border: 1px solid rgba(8, 127, 140, 0.12);
    }

    /* Floating Accent Badges over Hero Illustration */
    .hero-float-badge {
      position: absolute;
      z-index: 3;
      background-color: rgba(255, 255, 255, 0.96);
      border: 1px solid var(--border-light);
      border-radius: 14px;
      padding: 10px 14px;
      box-shadow: 0 10px 24px rgba(24, 51, 68, 0.11);
      display: none;
      align-items: center;
      gap: 10px;
      backdrop-filter: blur(6px);
      -webkit-backdrop-filter: blur(6px);
      animation: floatY 5.2s ease-in-out infinite;
    }

    @media (min-width: 600px) {
      .hero-float-badge {
        display: flex;
      }
    }

    .hero-float-badge.float-top {
      top: -14px;
      right: 16px;
      animation-delay: 0s;
    }

    .hero-float-badge.float-bottom {
      bottom: 72px;
      left: -14px;
      animation-delay: -2.4s;
    }

    .float-badge-icon {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background-color: var(--secondary);
      color: var(--primary);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .float-badge-title {
      font-family: var(--font-heading);
      font-size: 0.82rem;
      font-weight: 700;
      color: var(--text-navy);
      line-height: 1.2;
    }

    .float-badge-sub {
      font-size: 0.74rem;
      color: var(--text-muted);
      line-height: 1.2;
      margin-top: 2px;
    }

    /* Sparkle Twinkle inside Hero SVG */
    .sparkle-1 {
      transform-box: fill-box;
      transform-origin: center;
      animation: sparkleTwinkle 3.2s ease-in-out infinite;
    }

    .sparkle-2 {
      transform-box: fill-box;
      transform-origin: center;
      animation: sparkleTwinkle 3.8s ease-in-out 1.1s infinite;
    }

    .sparkle-3 {
      transform-box: fill-box;
      transform-origin: center;
      animation: sparkleTwinkle 4.2s ease-in-out 2.1s infinite;
    }

    .hero-caption-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-top: 16px;
      padding: 12px 16px;
      background-color: var(--bg-white);
      border-radius: var(--radius-md);
      box-shadow: var(--shadow-xs);
    }

    .hero-caption-title {
      font-family: var(--font-heading);
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--text-navy);
    }

    .hero-caption-sub {
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    .hero-status-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background-color: var(--secondary);
      color: var(--primary);
      font-size: 0.78rem;
      font-weight: 600;
      padding: 6px 12px;
      border-radius: var(--radius-full);
      white-space: nowrap;
    }

    .pulse-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background-color: var(--whatsapp);
      position: relative;
      flex-shrink: 0;
    }

    .pulse-dot::after {
      content: "";
      position: absolute;
      inset: -4px;
      border-radius: 50%;
      border: 2px solid var(--whatsapp);
      opacity: 0;
      animation: pulseRing 2.2s cubic-bezier(0.215, 0.61, 0.355, 1) infinite;
    }

    /* Minimal Desktop Scroll Cue */
    .scroll-cue {
      display: none;
      margin: 40px auto 0;
      width: fit-content;
      flex-direction: column;
      align-items: center;
      gap: 6px;
      color: var(--text-muted);
      font-size: 0.78rem;
      font-weight: 500;
      letter-spacing: 0.03em;
      transition: color 0.2s ease;
    }

    @media (min-width: 992px) {
      .scroll-cue {
        display: flex;
      }
    }

    .scroll-cue:hover {
      color: var(--primary);
    }

    .scroll-mouse {
      width: 22px;
      height: 34px;
      border: 2px solid var(--accent);
      border-radius: 12px;
      position: relative;
    }

    .scroll-mouse::after {
      content: "";
      position: absolute;
      top: 6px;
      left: 50%;
      width: 4px;
      height: 7px;
      margin-left: -2px;
      border-radius: 2px;
      background-color: var(--primary);
      animation: scrollBounce 1.8s ease-in-out infinite;
    }

    /* =====================================================================
       6. C. DENTAL SERVICES SECTION
       ===================================================================== */
    .services-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 22px;
    }

    @media (min-width: 600px) {
      .services-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (min-width: 992px) {
      .services-grid {
        grid-template-columns: repeat(3, 1fr);
        gap: 26px;
      }
    }

    .service-card {
      background-color: var(--bg-white);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      padding: 28px 24px;
      box-shadow: var(--shadow-xs);
      transition: var(--transition);
      display: flex;
      flex-direction: column;
      height: 100%;
    }

    .service-card:hover {
      transform: translateY(-6px);
      border-color: var(--accent);
      box-shadow: var(--shadow-md);
    }

    .service-icon-wrap {
      width: 56px;
      height: 56px;
      border-radius: 14px;
      background: linear-gradient(135deg, var(--secondary) 0%, var(--bg-light-blue) 100%);
      color: var(--primary);
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 20px;
      transition: var(--transition);
    }

    .service-card:hover .service-icon-wrap {
      background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
      color: var(--bg-white);
    }

    .service-title {
      font-size: 1.15rem;
      margin-bottom: 10px;
    }

    .service-desc {
      color: var(--text-muted);
      font-size: 0.94rem;
      margin-bottom: 18px;
      flex-grow: 1;
    }

    .service-link {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-family: var(--font-heading);
      font-size: 0.875rem;
      font-weight: 600;
      color: var(--primary);
      transition: gap 0.2s ease;
    }

    .service-card:hover .service-link {
      gap: 10px;
    }

    /* =====================================================================
       7. D. ABOUT THE DOCTOR SECTION
       ===================================================================== */
    .doctor-card {
      background-color: var(--bg-white);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-lg);
      padding: 28px;
      box-shadow: var(--shadow-sm);
      display: grid;
      grid-template-columns: 1fr;
      gap: 32px;
      align-items: center;
    }

    @media (min-width: 860px) {
      .doctor-card {
        grid-template-columns: 320px 1fr;
        padding: 44px;
        gap: 44px;
      }
    }

    .doctor-photo-placeholder {
      background: linear-gradient(160deg, var(--secondary) 0%, var(--bg-light-blue) 100%);
      border: 2px dashed var(--accent);
      border-radius: var(--radius-md);
      aspect-ratio: 4 / 4.4;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 24px;
      color: var(--primary);
    }

    .doctor-avatar-circle {
      width: 96px;
      height: 96px;
      border-radius: 50%;
      background-color: var(--bg-white);
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 14px;
      box-shadow: var(--shadow-xs);
    }

    .placeholder-tag {
      display: inline-block;
      background-color: var(--warning-bg);
      border: 1px solid var(--warning-border);
      color: var(--warning-text);
      font-family: monospace;
      font-size: 0.8rem;
      font-weight: 600;
      padding: 3px 8px;
      border-radius: 6px;
    }

    .doctor-meta-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 12px;
      margin: 18px 0 22px;
    }

    @media (min-width: 560px) {
      .doctor-meta-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .doctor-meta-box {
      background-color: var(--bg-light-blue);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-sm);
      padding: 12px 16px;
    }

    .doctor-meta-label {
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-muted);
      font-weight: 600;
      margin-bottom: 4px;
    }

    .doctor-bio-placeholder {
      background-color: #FAFCFD;
      border: 1px dashed var(--border-light);
      border-radius: var(--radius-md);
      padding: 18px 20px;
      color: var(--text-muted);
      font-size: 0.95rem;
      margin-bottom: 24px;
    }

    /* =====================================================================
       8. E. WHY CHOOSE MANASA DENTAL CARE
       ===================================================================== */
    .features-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 22px;
    }

    @media (min-width: 580px) {
      .features-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (min-width: 992px) {
      .features-grid {
        grid-template-columns: repeat(4, 1fr);
      }
    }

    .feature-card {
      background-color: var(--bg-white);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      padding: 28px 22px;
      text-align: center;
      box-shadow: var(--shadow-xs);
      transition: var(--transition);
    }

    .feature-card:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow-md);
      border-color: var(--accent);
    }

    .feature-icon {
      width: 60px;
      height: 60px;
      border-radius: 50%;
      background-color: var(--secondary);
      color: var(--primary);
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto 18px;
    }

    .feature-title {
      font-size: 1.08rem;
      margin-bottom: 10px;
    }

    .feature-desc {
      font-size: 0.92rem;
      color: var(--text-muted);
    }

    /* =====================================================================
       9. F. PATIENT REVIEWS SECTION
       ===================================================================== */
    .google-summary-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 14px;
      background-color: var(--bg-white);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-full);
      padding: 12px 24px;
      max-width: max-content;
      margin: 0 auto 36px;
      box-shadow: var(--shadow-xs);
    }

    .sample-notice {
      background-color: var(--warning-bg);
      border: 1px solid var(--warning-border);
      color: var(--warning-text);
      border-radius: var(--radius-sm);
      padding: 12px 18px;
      font-size: 0.88rem;
      text-align: center;
      max-width: 780px;
      margin: 0 auto 32px;
    }

    .reviews-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 24px;
    }

    @media (min-width: 768px) {
      .reviews-grid {
        grid-template-columns: repeat(3, 1fr);
      }
    }

    .review-card {
      background-color: var(--bg-white);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      padding: 26px;
      box-shadow: var(--shadow-xs);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 20px;
    }

    .review-card-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
    }

    .review-placeholder-body {
      background-color: var(--bg-light-blue);
      border: 1px dashed var(--accent);
      border-radius: var(--radius-sm);
      padding: 16px;
      font-size: 0.93rem;
      color: var(--text-navy);
    }

    .review-author {
      display: flex;
      align-items: center;
      gap: 12px;
      padding-top: 14px;
      border-top: 1px solid var(--border-light);
    }

    .review-avatar {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background-color: var(--secondary);
      color: var(--primary);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
      font-size: 0.9rem;
      flex-shrink: 0;
    }

    /* =====================================================================
       10. G. CLINIC GALLERY SECTION
       ===================================================================== */
    .gallery-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 24px;
    }

    @media (min-width: 640px) {
      .gallery-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .gallery-card {
      background-color: var(--bg-white);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      overflow: hidden;
      box-shadow: var(--shadow-xs);
      transition: var(--transition);
    }

    .gallery-card:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow-md);
    }

    .gallery-placeholder-frame {
      position: relative;
      background: linear-gradient(135deg, var(--bg-light-blue) 0%, var(--secondary) 100%);
      aspect-ratio: 16 / 10;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
      border-bottom: 1px solid var(--border-light);
    }

    .gallery-badge {
      position: absolute;
      top: 12px;
      right: 12px;
      background-color: rgba(255, 255, 255, 0.92);
      color: var(--primary);
      font-size: 0.75rem;
      font-weight: 600;
      padding: 4px 10px;
      border-radius: var(--radius-full);
      border: 1px solid var(--border-light);
    }

    .gallery-info {
      padding: 18px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .gallery-title {
      font-size: 1.05rem;
    }

    .gallery-sub {
      font-size: 0.83rem;
      color: var(--text-muted);
    }

    /* =====================================================================
       11. H. APPOINTMENT BOOKING FORM
       ===================================================================== */
    .booking-wrapper {
      background: linear-gradient(135deg, var(--bg-light-blue) 0%, var(--secondary) 100%);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-lg);
      padding: 28px 22px;
      box-shadow: var(--shadow-sm);
      display: grid;
      grid-template-columns: 1fr;
      gap: 32px;
      align-items: center;
    }

    @media (min-width: 900px) {
      .booking-wrapper {
        grid-template-columns: 0.9fr 1.1fr;
        padding: 48px;
        gap: 48px;
      }
    }

    .booking-info-list {
      list-style: none;
      margin-top: 22px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .booking-info-list li {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      font-size: 0.95rem;
      color: var(--text-navy);
    }

    .check-circle {
      width: 24px;
      height: 24px;
      border-radius: 50%;
      background-color: var(--primary);
      color: var(--bg-white);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      margin-top: 2px;
    }

    .booking-form-card {
      background-color: var(--bg-white);
      border-radius: var(--radius-md);
      padding: 26px 22px;
      box-shadow: var(--shadow-md);
      border: 1px solid var(--border-light);
    }

    @media (min-width: 600px) {
      .booking-form-card {
        padding: 34px;
      }
    }

    .form-group {
      margin-bottom: 18px;
    }

    .form-label {
      display: block;
      font-family: var(--font-heading);
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--text-navy);
      margin-bottom: 6px;
    }

    .form-label span {
      color: var(--error);
    }

    .form-control {
      width: 100%;
      height: 48px;
      padding: 10px 14px;
      border-radius: var(--radius-sm);
      border: 1.5px solid var(--border-light);
      background-color: var(--bg-white);
      color: var(--text-navy);
      font-size: 0.96rem;
      transition: border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .form-control:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(8, 127, 140, 0.14);
    }

    .form-control.is-invalid {
      border-color: var(--error);
    }

    .field-error {
      color: var(--error);
      font-size: 0.82rem;
      margin-top: 5px;
      display: none;
    }

    .field-error.visible {
      display: block;
    }

    .form-feedback {
      border-radius: var(--radius-sm);
      padding: 12px 14px;
      font-size: 0.88rem;
      margin-bottom: 16px;
      display: none;
    }

    .form-feedback.error {
      display: block;
      background-color: #FDECEA;
      border: 1px solid #F5C2C7;
      color: #842029;
    }

    .form-feedback.success {
      display: block;
      background-color: #E8F7EE;
      border: 1px solid #B7E4C7;
      color: #155724;
    }

    .form-submit-btn {
      width: 100%;
      font-size: 1rem;
    }

    .form-helper-note {
      font-size: 0.8rem;
      color: var(--text-muted);
      text-align: center;
      margin-top: 12px;
    }

    /* =====================================================================
       12. I. CONTACT & LOCATION SECTION
       ===================================================================== */
    .contact-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 28px;
    }

    @media (min-width: 960px) {
      .contact-grid {
        grid-template-columns: 1fr 1.15fr;
        gap: 36px;
        align-items: stretch;
      }
    }

    .contact-card {
      background-color: var(--bg-white);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      padding: 28px 24px;
      box-shadow: var(--shadow-xs);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 24px;
    }

    .contact-item {
      display: flex;
      align-items: flex-start;
      gap: 14px;
      margin-bottom: 20px;
    }

    .contact-item:last-child {
      margin-bottom: 0;
    }

    .contact-icon {
      width: 42px;
      height: 42px;
      border-radius: 12px;
      background-color: var(--secondary);
      color: var(--primary);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .contact-label {
      font-family: var(--font-heading);
      font-size: 0.85rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.03em;
      color: var(--text-muted);
      margin-bottom: 3px;
    }

    .contact-value {
      font-size: 0.98rem;
      color: var(--text-navy);
      font-weight: 500;
    }

    .contact-value a {
      color: var(--primary);
      font-weight: 600;
    }

    .contact-value a:hover {
      text-decoration: underline;
    }

    .contact-cta-group {
      display: grid;
      grid-template-columns: 1fr;
      gap: 10px;
    }

    @media (min-width: 480px) {
      .contact-cta-group {
        grid-template-columns: repeat(3, 1fr);
      }
    }

    .contact-cta-group .btn {
      padding: 12px 14px;
      font-size: 0.86rem;
    }

    .map-card {
      background-color: var(--bg-white);
      border: 1px solid var(--border-light);
      border-radius: var(--radius-md);
      overflow: hidden;
      box-shadow: var(--shadow-xs);
      min-height: 360px;
      display: flex;
      flex-direction: column;
    }

    .map-card iframe {
      width: 100%;
      height: 100%;
      min-height: 360px;
      border: 0;
      flex-grow: 1;
    }

    /* =====================================================================
       13. J. FOOTER
       ===================================================================== */
    .site-footer {
      background-color: var(--text-navy);
      color: #DCE9F0;
      padding: 60px 0 32px;
    }

    .footer-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 36px;
      padding-bottom: 40px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.12);
    }

    @media (min-width: 768px) {
      .footer-grid {
        grid-template-columns: 1.4fr 0.8fr 1.2fr;
        gap: 44px;
      }
    }

    .footer-brand-name {
      font-family: var(--font-heading);
      font-size: 1.3rem;
      font-weight: 700;
      color: var(--bg-white);
    }

    .footer-brand-telugu {
      font-size: 0.98rem;
      color: var(--accent);
      font-weight: 600;
      margin-top: 2px;
      margin-bottom: 12px;
    }

    .footer-tagline {
      font-size: 0.94rem;
      color: #B4CBD8;
      max-width: 340px;
    }

    .footer-heading {
      font-family: var(--font-heading);
      font-size: 1rem;
      font-weight: 600;
      color: var(--bg-white);
      margin-bottom: 16px;
    }

    .footer-links {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .footer-links a {
      color: #B4CBD8;
      font-size: 0.93rem;
      transition: color 0.2s ease;
    }

    .footer-links a:hover {
      color: var(--accent);
    }

    .footer-contact-text {
      font-size: 0.93rem;
      color: #B4CBD8;
      margin-bottom: 12px;
    }

    .footer-contact-text a {
      color: var(--bg-white);
      font-weight: 600;
    }

    .footer-bottom {
      padding-top: 24px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      font-size: 0.86rem;
      color: #96B2C2;
    }

    /* =====================================================================
       14. FLOATING WHATSAPP BUTTON & MOBILE STICKY CALL BAR
       ===================================================================== */
    .floating-whatsapp {
      position: fixed;
      right: 18px;
      bottom: 78px; /* Sits cleanly above mobile sticky call bar */
      z-index: 990;
      display: inline-flex;
      align-items: center;
      gap: 10px;
      background-color: var(--whatsapp);
      color: var(--bg-white);
      padding: 13px 18px;
      border-radius: var(--radius-full);
      font-family: var(--font-heading);
      font-weight: 600;
      font-size: 0.9rem;
      box-shadow: 0 10px 26px rgba(31, 168, 85, 0.36);
      transition: var(--transition);
    }

    .floating-whatsapp::before {
      content: "";
      position: absolute;
      inset: -3px;
      border-radius: var(--radius-full);
      border: 2px solid rgba(31, 168, 85, 0.55);
      opacity: 0;
      pointer-events: none;
      animation: whatsappPulse 2.8s cubic-bezier(0.215, 0.61, 0.355, 1) infinite;
    }

    @media (min-width: 768px) {
      .floating-whatsapp {
        right: 26px;
        bottom: 26px;
      }
    }

    .floating-whatsapp:hover {
      background-color: var(--whatsapp-dark);
      transform: translateY(-3px);
    }

    .floating-whatsapp-label {
      display: none;
    }

    @media (min-width: 480px) {
      .floating-whatsapp-label {
        display: inline;
      }
    }

    .mobile-sticky-bar {
      position: fixed;
      left: 0;
      right: 0;
      bottom: 0;
      z-index: 995;
      background-color: var(--bg-white);
      border-top: 1px solid var(--border-light);
      box-shadow: 0 -4px 18px rgba(24, 51, 68, 0.08);
      padding: 8px 14px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    @media (min-width: 768px) {
      .mobile-sticky-bar {
        display: none;
      }
    }

    .mobile-sticky-bar .btn {
      padding: 10px 12px;
      font-size: 0.88rem;
      min-height: 44px;
    }

    /* =====================================================================
       15. FRONT-PAGE ANIMATIONS & SCROLL REVEALS
       ===================================================================== */
    @keyframes heroFadeUp {
      from {
        opacity: 0;
        transform: translateY(18px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @keyframes floatY {
      0%, 100% {
        transform: translateY(0);
      }
      50% {
        transform: translateY(-7px);
      }
    }

    @keyframes sparkleTwinkle {
      0%, 100% {
        opacity: 0.35;
        transform: scale(0.85);
      }
      50% {
        opacity: 1;
        transform: scale(1.18);
      }
    }

    @keyframes ambientBreathe {
      0%, 100% {
        opacity: 0.72;
        transform: scale(0.98);
      }
      50% {
        opacity: 1;
        transform: scale(1.03);
      }
    }

    @keyframes pulseRing {
      0% {
        transform: scale(0.85);
        opacity: 0.75;
      }
      100% {
        transform: scale(2.1);
        opacity: 0;
      }
    }

    @keyframes whatsappPulse {
      0% {
        transform: scale(0.96);
        opacity: 0.65;
      }
      70% {
        transform: scale(1.12);
        opacity: 0;
      }
      100% {
        transform: scale(1.12);
        opacity: 0;
      }
    }

    @keyframes drawUnderline {
      to {
        stroke-dashoffset: 0;
      }
    }

    @keyframes scrollBounce {
      0%, 100% {
        transform: translateY(0);
        opacity: 0.45;
      }
      50% {
        transform: translateY(9px);
        opacity: 1;
      }
    }

    /* Staggered Hero Entrance Classes */
    .hero-stagger {
      opacity: 0;
      animation: heroFadeUp 0.65s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .hero-stagger.delay-1 { animation-delay: 0.05s; }
    .hero-stagger.delay-2 { animation-delay: 0.14s; }
    .hero-stagger.delay-3 { animation-delay: 0.22s; }
    .hero-stagger.delay-4 { animation-delay: 0.30s; }
    .hero-stagger.delay-5 { animation-delay: 0.38s; }
    .hero-stagger.delay-6 { animation-delay: 0.45s; }

    .reveal {
      opacity: 0;
      transform: translateY(22px);
      transition: opacity 0.6s ease, transform 0.6s ease;
    }

    .reveal.visible {
      opacity: 1;
      transform: translateY(0);
    }

    @media (prefers-reduced-motion: reduce) {
      html {
        scroll-behavior: auto;
      }
      .hero-stagger,
      .hero-float-badge,
      .hero-ambient-blob,
      .sparkle-1,
      .sparkle-2,
      .sparkle-3,
      .pulse-dot::after,
      .floating-whatsapp::before,
      .scroll-mouse::after,
      .hero-highlight-curve path {
        animation: none !important;
        opacity: 1 !important;
        transform: none !important;
        stroke-dashoffset: 0 !important;
      }
      .btn-primary::after {
        display: none;
      }
      .reveal {
        opacity: 1;
        transform: none;
        transition: none;
      }
    }
  </style>
</head>
<body>

  <!-- =====================================================================
       A. STICKY NAVIGATION HEADER
       ===================================================================== -->
  <header class="site-header" id="siteHeader">
    <div class="container header-inner">
      <!-- Clinic Logo & Bilingual Name -->
      <a href="#home" class="brand" aria-label="Manasa Dental Care Home">
        <div class="brand-icon" aria-hidden="true">
          <!-- Custom Dental Tooth & Sparkle SVG Logo -->
          <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M12 3C9.5 3 7.8 4.4 6.2 4.4C4.4 4.4 3 5.8 3 8.1C3 11.4 4.6 14.3 5.5 17.5C6.1 19.7 6.8 21 8.1 21C9.4 21 9.8 19.2 10.4 17.2C10.8 15.8 11.3 15.2 12 15.2C12.7 15.2 13.2 15.8 13.6 17.2C14.2 19.2 14.6 21 15.9 21C17.2 21 17.9 19.7 18.5 17.5C19.4 14.3 21 11.4 21 8.1C21 5.8 19.6 4.4 17.8 4.4C16.2 4.4 14.5 3 12 3Z"/>
          </svg>
        </div>
        <div class="brand-text">
          <span class="brand-name">Manasa Dental Care</span>
          <span class="brand-telugu">మానస డెంటల్ కేర్</span>
        </div>
      </a>

      <!-- Desktop Navigation Links -->
      <nav class="nav-desktop" aria-label="Primary Navigation">
        <a href="#home" class="nav-link">Home</a>
        <a href="#services" class="nav-link">Services</a>
        <a href="#about" class="nav-link">About</a>
        <a href="#reviews" class="nav-link">Reviews</a>
        <a href="#contact" class="nav-link">Contact</a>
      </nav>

      <!-- Header Right Actions -->
      <div class="header-actions">
        <a href="tel:+918106128672" class="btn btn-primary btn-sm header-call-desktop">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
            <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/>
          </svg>
          Call Now
        </a>

        <button
          type="button"
          class="hamburger-btn"
          id="hamburgerBtn"
          aria-label="Toggle navigation menu"
          aria-expanded="false"
          aria-controls="mobileMenu"
        >
          <svg id="hamburgerIcon" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round">
            <line x1="3" y1="6" x2="21" y2="6"></line>
            <line x1="3" y1="12" x2="21" y2="12"></line>
            <line x1="3" y1="18" x2="21" y2="18"></line>
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Dropdown Navigation -->
    <nav class="mobile-menu" id="mobileMenu" aria-label="Mobile Navigation">
      <a href="#home" class="mobile-nav-link">Home</a>
      <a href="#services" class="mobile-nav-link">Services</a>
      <a href="#about" class="mobile-nav-link">About</a>
      <a href="#reviews" class="mobile-nav-link">Reviews</a>
      <a href="#contact" class="mobile-nav-link">Contact</a>
      <div class="mobile-menu-cta">
        <a href="tel:+918106128672" class="btn btn-secondary btn-sm">Call Now</a>
        <a href="#appointment" class="btn btn-primary btn-sm">Book Visit</a>
      </div>
    </nav>
  </header>

  <main>
    <!-- =====================================================================
         B. HERO SECTION
         ===================================================================== -->
    <section class="hero" id="home">
      <div class="container hero-grid">
        <!-- Left Column: Copy, Rating Badge, CTAs & Trust Strip -->
        <div>
          <div class="hero-badges-row hero-stagger delay-1">
            <div class="google-badge" aria-label="Google Rating 4.9 out of 5 based on 186 reviews">
              <!-- Google 'G' Emblem SVG -->
              <svg width="20" height="20" viewBox="0 0 24 24" aria-hidden="true">
                <path fill="#4285F4" d="M23.49 12.27c0-.79-.07-1.54-.19-2.27H12v4.51h6.47c-.29 1.48-1.14 2.73-2.4 3.58v3h3.86c2.26-2.09 3.56-5.17 3.56-8.82z"/>
                <path fill="#34A853" d="M12 24c3.24 0 5.95-1.08 7.93-2.91l-3.86-3c-1.08.72-2.45 1.16-4.07 1.16-3.13 0-5.78-2.11-6.73-4.96H1.29v3.09C3.26 21.3 7.31 24 12 24z"/>
                <path fill="#FBBC05" d="M5.27 14.29c-.25-.72-.38-1.49-.38-2.29s.14-1.57.38-2.29V6.62H1.29C.47 8.24 0 10.06 0 12s.47 3.76 1.29 5.38l3.98-3.09z"/>
                <path fill="#EA4335" d="M12 4.75c1.77 0 3.35.61 4.6 1.8l3.42-3.42C17.95 1.19 15.24 0 12 0 7.31 0 3.26 2.7 1.29 6.62l3.98 3.09c.95-2.85 3.6-4.96 6.73-4.96z"/>
              </svg>
              <span class="google-stars" aria-hidden="true">★★★★★</span>
              <span class="google-rating-text">4.9/5 <span>(186 reviews)</span></span>
            </div>

            <div class="hero-live-pill">
              <span class="pulse-dot" aria-hidden="true"></span>
              <span>Opens at 10:00 AM • Moosapet X Road</span>
            </div>
          </div>

          <h1 class="hero-title hero-stagger delay-2">
            Gentle, Affordable
            <span class="hero-highlight">
              Dental Care
              <svg class="hero-highlight-curve" viewBox="0 0 210 12" preserveAspectRatio="none" aria-hidden="true">
                <path d="M2 9 C55 2, 155 2, 208 8" />
              </svg>
            </span>
            in Moosapet
          </h1>

          <p class="hero-subtitle hero-stagger delay-3">
            Your smile deserves the best care. Experience comfortable, patient-friendly dental treatments at Manasa Dental Care.
          </p>

          <div class="hero-actions hero-stagger delay-4">
            <a href="#appointment" class="btn btn-primary">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
                <rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
                <line x1="16" y1="2" x2="16" y2="6"></line>
                <line x1="8" y1="2" x2="8" y2="6"></line>
                <line x1="3" y1="10" x2="21" y2="10"></line>
              </svg>
              Book Appointment
            </a>
            <a href="tel:+918106128672" class="btn btn-secondary">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
                <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/>
              </svg>
              Call Now: 081061 28672
            </a>
          </div>

          <!-- Trust Indicators (Patient comfort & hygiene without unsupported claims) -->
          <div class="trust-strip hero-stagger delay-5">
            <div class="trust-item">
              <div class="trust-icon" aria-hidden="true">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                  <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
                </svg>
              </div>
              <span>Strict Hygiene &amp; Sterilisation</span>
            </div>

            <div class="trust-item">
              <div class="trust-icon" aria-hidden="true">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                  <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/>
                </svg>
              </div>
              <span>Gentle, Patient-First Approach</span>
            </div>

            <div class="trust-item">
              <div class="trust-icon" aria-hidden="true">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                  <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
                  <circle cx="12" cy="10" r="3"/>
                </svg>
              </div>
              <span>Moosapet X Road, Hyderabad</span>
            </div>
          </div>
        </div>

        <!-- Right Column: Dental Clinic Visual Card with Ambient Glow & Floating Badges -->
        <!-- REPLACE HERO IMAGE: Replace the SVG inside .hero-illustration-box with an actual high-resolution clinic or dentist photograph when ready. -->
        <div class="hero-visual-wrap hero-stagger delay-6">
          <div class="hero-ambient-blob" aria-hidden="true"></div>

          <!-- Floating Accent Badge 1 -->
          <div class="hero-float-badge float-top" aria-hidden="true">
            <div class="float-badge-icon">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="#F4B400">
                <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/>
              </svg>
            </div>
            <div>
              <div class="float-badge-title">4.9★ Rated</div>
              <div class="float-badge-sub">186 Google Reviews</div>
            </div>
          </div>

          <!-- Floating Accent Badge 2 -->
          <div class="hero-float-badge float-bottom" aria-hidden="true">
            <div class="float-badge-icon">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
                <polyline points="9 12 11 14 15 10"/>
              </svg>
            </div>
            <div>
              <div class="float-badge-title">Sterilised &amp; Gentle</div>
              <div class="float-badge-sub">Clean Clinical Care</div>
            </div>
          </div>

          <div class="hero-visual-card">
            <div class="hero-illustration-box">
              <svg viewBox="0 0 540 380" width="100%" height="auto" role="img" aria-label="Modern dental clinic care illustration">
                <defs>
                  <linearGradient id="clinicBg" x1="0" y1="0" x2="1" y2="1">
                    <stop offset="0%" stop-color="#EFF8FC"/>
                    <stop offset="100%" stop-color="#DDF4F3"/>
                  </linearGradient>
                  <linearGradient id="tealGrad" x1="0" y1="0" x2="1" y2="1">
                    <stop offset="0%" stop-color="#087F8C"/>
                    <stop offset="100%" stop-color="#46B8C5"/>
                  </linearGradient>
                </defs>
                <rect width="540" height="380" fill="url(#clinicBg)"/>
                <!-- Decorative soft circles -->
                <circle cx="460" cy="70" r="95" fill="#FFFFFF" opacity="0.55"/>
                <circle cx="80" cy="310" r="85" fill="#FFFFFF" opacity="0.5"/>
                <!-- Stylized Modern Dental Suite Backdrop -->
                <rect x="65" y="55" width="410" height="250" rx="22" fill="#FFFFFF" stroke="#D5E8EE" stroke-width="2"/>
                <!-- Overhead Dental Lamp -->
                <path d="M180 55 L180 95 L235 120" fill="none" stroke="#087F8C" stroke-width="6" stroke-linecap="round" stroke-linejoin="round"/>
                <rect x="222" y="108" width="46" height="22" rx="11" transform="rotate(22 222 108)" fill="url(#tealGrad)"/>
                <polygon points="240,132 215,175 275,175" fill="#DDF4F3" opacity="0.7"/>
                <!-- Ergonomic Dental Chair -->
                <path d="M155 245 Q175 180 220 185 L295 215 Q335 225 365 210" fill="none" stroke="#087F8C" stroke-width="18" stroke-linecap="round"/>
                <rect x="215" y="232" width="70" height="36" rx="10" fill="#183344"/>
                <rect x="195" y="264" width="110" height="14" rx="7" fill="#087F8C"/>
                <!-- Central Healthy Tooth Emblem Card -->
                <rect x="330" y="92" width="115" height="130" rx="18" fill="#EFF8FC" stroke="#46B8C5" stroke-width="2"/>
                <path d="M387.5 118 C377 118 370 124 363 124 C355 124 349 130 349 140 C349 154 356 167 360 181 C362.5 190 365.5 196 371 196 C376.5 196 378 188 380.5 179.5 C382.2 173.5 384.5 171 387.5 171 C390.5 171 392.8 173.5 394.5 179.5 C397 188 398.5 196 404 196 C409.5 196 412.5 190 415 181 C419 167 426 154 426 140 C426 130 420 124 412 124 C405 124 398 118 387.5 118 Z" fill="url(#tealGrad)"/>
                <!-- Twinkling Sparkles -->
                <path class="sparkle-1" d="M418 104 L420.5 111 L427.5 113.5 L420.5 116 L418 123 L415.5 116 L408.5 113.5 L415.5 111 Z" fill="#087F8C"/>
                <path class="sparkle-2" d="M354 106 L355.8 110.5 L360.5 112.2 L355.8 114 L354 118.5 L352.2 114 L347.5 112.2 L352.2 110.5 Z" fill="#46B8C5"/>
                <path class="sparkle-3" d="M424 196 L425.4 199.6 L429 201 L425.4 202.4 L424 206 L422.6 202.4 L419 201 L422.6 199.6 Z" fill="#087F8C"/>
                <!-- Bottom Clinic Label inside SVG -->
                <rect x="95" y="322" width="350" height="36" rx="18" fill="#FFFFFF" stroke="#D5E8EE" stroke-width="1.5"/>
                <text x="270" y="345" text-anchor="middle" font-family="Poppins, sans-serif" font-size="13" font-weight="600" fill="#183344">
                  Manasa Dental Care • Moosapet X Road
                </text>
              </svg>
            </div>

            <div class="hero-caption-bar">
              <div>
                <div class="hero-caption-title">Comfortable Family Dental Clinic</div>
                <div class="hero-caption-sub">Opens daily from 10:00 AM • Towards HITEC City</div>
              </div>
              <span class="hero-status-pill">
                <span class="pulse-dot"></span>
                Moosapet, Hyd
              </span>
            </div>
          </div>
        </div>
      </div>

      <!-- Minimal Desktop Scroll Cue -->
      <a href="#services" class="scroll-cue" aria-label="Scroll down to explore dental services">
        <span class="scroll-mouse" aria-hidden="true"></span>
        <span>Explore Services</span>
      </a>
    </section>

    <!-- =====================================================================
         C. DENTAL SERVICES SECTION
         ===================================================================== -->
    <section class="section" id="services">
      <div class="container">
        <div class="section-header reveal">
          <span class="section-eyebrow">Our Treatments</span>
          <h2 class="section-title">Comprehensive Dental Services</h2>
          <p class="section-subtitle">
            Thoughtful, gentle dental care tailored for adults and children at our Moosapet clinic.
          </p>
        </div>

        <div class="services-grid">
          <!-- 1. Root Canal Treatment -->
          <article class="service-card reveal">
            <div class="service-icon-wrap" aria-hidden="true">
              <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M12 3C9.5 3 7.8 4.4 6.2 4.4C4.4 4.4 3 5.8 3 8.1C3 11.4 4.6 14.3 5.5 17.5C6.1 19.7 6.8 21 8.1 21C9.4 21 9.8 19.2 10.4 17.2C10.8 15.8 11.3 15.2 12 15.2C12.7 15.2 13.2 15.8 13.6 17.2C14.2 19.2 14.6 21 15.9 21C17.2 21 17.9 19.7 18.5 17.5C19.4 14.3 21 11.4 21 8.1C21 5.8 19.6 4.4 17.8 4.4C16.2 4.4 14.5 3 12 3Z"/>
                <path d="M9.5 9.5L8.2 16"/>
                <path d="M14.5 9.5L15.8 16"/>
              </svg>
            </div>
            <h3 class="service-title">Root Canal Treatment</h3>
            <p class="service-desc">
              Gentle care to relieve tooth pain, remove deep infection, and preserve your natural tooth comfortably.
            </p>
            <a href="#appointment" class="service-link" data-service="Root Canal Treatment">
              Book Consultation <span aria-hidden="true">→</span>
            </a>
          </article>

          <!-- 2. Dental Implants -->
          <article class="service-card reveal">
            <div class="service-icon-wrap" aria-hidden="true">
              <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M7 6C7 4.3 8.3 3 10 3H14C15.7 3 17 4.3 17 6V9C17 10.1 16.1 11 15 11H9C7.9 11 7 10.1 7 9V6Z"/>
                <path d="M10 11V20L12 21L14 20V11"/>
                <line x1="9" y1="14" x2="15" y2="14"/>
                <line x1="9.5" y1="17" x2="14.5" y2="17"/>
              </svg>
            </div>
            <h3 class="service-title">Dental Implants</h3>
            <p class="service-desc">
              Sturdy, natural-looking replacements for missing teeth designed to restore comfortable chewing and confidence.
            </p>
            <a href="#appointment" class="service-link" data-service="Dental Implants">
              Book Consultation <span aria-hidden="true">→</span>
            </a>
          </article>

          <!-- 3. Braces and Aligners -->
          <article class="service-card reveal">
            <div class="service-icon-wrap" aria-hidden="true">
              <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M4 12C4 16.4 7.6 20 12 20C16.4 20 20 16.4 20 12"/>
                <line x1="3" y1="12" x2="21" y2="12"/>
                <rect x="7" y="10" width="3" height="4" rx="0.8"/>
                <rect x="14" y="10" width="3" height="4" rx="0.8"/>
              </svg>
            </div>
            <h3 class="service-title">Braces and Aligners</h3>
            <p class="service-desc">
              Orthodontic solutions using conventional braces or clear aligners to gently guide teeth into better alignment.
            </p>
            <a href="#appointment" class="service-link" data-service="Braces and Aligners">
              Book Consultation <span aria-hidden="true">→</span>
            </a>
          </article>

          <!-- 4. Teeth Cleaning and Whitening -->
          <article class="service-card reveal">
            <div class="service-icon-wrap" aria-hidden="true">
              <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M12 3L13.8 8.2L19 10L13.8 11.8L12 17L10.2 11.8L5 10L10.2 8.2L12 3Z"/>
                <path d="M19 16L19.8 18.2L22 19L19.8 19.8L19 22L18.2 19.8L16 19L18.2 18.2L19 16Z"/>
              </svg>
            </div>
            <h3 class="service-title">Teeth Cleaning and Whitening</h3>
            <p class="service-desc">
              Professional scaling and polishing to remove plaque, tartar, and surface stains for healthier gums and a fresher smile.
            </p>
            <a href="#appointment" class="service-link" data-service="Teeth Cleaning and Whitening">
              Book Consultation <span aria-hidden="true">→</span>
            </a>
          </article>

          <!-- 5. Fillings and Crowns -->
          <article class="service-card reveal">
            <div class="service-icon-wrap" aria-hidden="true">
              <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M4 8L8 12L12 6L16 12L20 8V18C20 19.1 19.1 20 18 20H6C4.9 20 4 19.1 4 18V8Z"/>
                <line x1="4" y1="16" x2="20" y2="16"/>
              </svg>
            </div>
            <h3 class="service-title">Fillings and Crowns</h3>
            <p class="service-desc">
              Tooth-coloured restorative fillings and custom dental crowns to repair cavities and protect weakened teeth.
            </p>
            <a href="#appointment" class="service-link" data-service="Fillings and Crowns">
              Book Consultation <span aria-hidden="true">→</span>
            </a>
          </article>

          <!-- 6. Tooth Extraction -->
          <article class="service-card reveal">
            <div class="service-icon-wrap" aria-hidden="true">
              <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M12 4C9.8 4 8.3 5.2 7 5.2C5.4 5.2 4.2 6.4 4.2 8.4C4.2 11.2 5.6 13.7 6.4 16.4C6.9 18.2 7.5 19.4 8.6 19.4C9.7 19.4 10.1 17.8 10.6 16.1C11 14.9 11.4 14.4 12 14.4C12.6 14.4 13 14.9 13.4 16.1C13.9 17.8 14.3 19.4 15.4 19.4C16.5 19.4 17.1 18.2 17.6 16.4C18.4 13.7 19.8 11.2 19.8 8.4C19.8 6.4 18.6 5.2 17 5.2C15.7 5.2 14.2 4 12 4Z"/>
                <path d="M9 2L12 4L15 2"/>
              </svg>
            </div>
            <h3 class="service-title">Tooth Extraction</h3>
            <p class="service-desc">
              Careful, hygienic removal of damaged or problematic teeth with clear aftercare instructions for smooth recovery.
            </p>
            <a href="#appointment" class="service-link" data-service="Tooth Extraction">
              Book Consultation <span aria-hidden="true">→</span>
            </a>
          </article>

          <!-- 7. Kids Dentistry -->
          <article class="service-card reveal">
            <div class="service-icon-wrap" aria-hidden="true">
              <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <circle cx="12" cy="12" r="9"/>
                <path d="M8.5 14C9.3 15.5 10.6 16.2 12 16.2C13.4 16.2 14.7 15.5 15.5 14"/>
                <circle cx="9" cy="10" r="1" fill="currentColor"/>
                <circle cx="15" cy="10" r="1" fill="currentColor"/>
              </svg>
            </div>
            <h3 class="service-title">Kids Dentistry</h3>
            <p class="service-desc">
              Friendly, reassuring dental checkups and preventive care designed to keep young smiles healthy and stress-free.
            </p>
            <a href="#appointment" class="service-link" data-service="Kids Dentistry">
              Book Consultation <span aria-hidden="true">→</span>
            </a>
          </article>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         D. ABOUT THE DOCTOR SECTION
         ===================================================================== -->
    <section class="section section-alt" id="about">
      <div class="container">
        <div class="section-header reveal">
          <span class="section-eyebrow">Meet Your Dentist</span>
          <h2 class="section-title">About the Doctor</h2>
          <p class="section-subtitle">
            Dedicated to listening patiently, explaining treatment options clearly, and keeping every visit comfortable.
          </p>
        </div>

        <div class="doctor-card reveal">
          <!-- REPLACE DOCTOR PHOTO: Replace .doctor-photo-placeholder with an <img> tag containing the verified doctor photograph -->
          <div class="doctor-photo-placeholder" role="img" aria-label="Doctor photograph placeholder">
            <div class="doctor-avatar-circle" aria-hidden="true">
              <svg width="46" height="46" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/>
                <circle cx="12" cy="7" r="4"/>
              </svg>
            </div>
            <strong style="margin-bottom: 6px; font-family: var(--font-heading);">Doctor Photograph</strong>
            <span class="placeholder-tag">[DOCTOR PHOTO PLACEHOLDER]</span>
            <p style="font-size: 0.8rem; color: var(--text-muted); margin-top: 10px;">
              Add verified portrait photo of the clinic doctor before publishing.
            </p>
          </div>

          <!-- Doctor Details with Clearly Marked Placeholders -->
          <div>
            <span class="section-eyebrow" style="margin-bottom: 10px;">Lead Dental Surgeon</span>
            <h3 style="font-size: 1.7rem; margin-bottom: 6px;">
              <span class="placeholder-tag" style="font-size: 1.15rem;">[DOCTOR NAME]</span>
            </h3>

            <div class="doctor-meta-grid">
              <div class="doctor-meta-box">
                <div class="doctor-meta-label">Qualifications</div>
                <div><span class="placeholder-tag">[QUALIFICATIONS]</span></div>
              </div>
              <div class="doctor-meta-box">
                <div class="doctor-meta-label">Clinical Experience</div>
                <div><span class="placeholder-tag">[YEARS OF EXPERIENCE]</span></div>
              </div>
            </div>

            <!-- REPLACE DOCTOR BIO: Insert verified doctor introduction and areas of clinical focus -->
            <div class="doctor-bio-placeholder">
              <strong style="color: var(--text-navy); display: block; margin-bottom: 6px;">
                [DOCTOR INTRODUCTION PLACEHOLDER]
              </strong>
              Replace this block with the doctor's verified background, approach to gentle patient care, and commitment to helping families in Moosapet and nearby Hyderabad communities maintain healthy smiles.
            </div>

            <div style="display: flex; flex-wrap: wrap; gap: 12px;">
              <a href="#appointment" class="btn btn-primary">Book a Consultation</a>
              <a href="tel:+918106128672" class="btn btn-secondary">Call Clinic</a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         E. WHY CHOOSE MANASA DENTAL CARE
         ===================================================================== -->
    <section class="section" id="why-us">
      <div class="container">
        <div class="section-header reveal">
          <span class="section-eyebrow">Patient-Focused Care</span>
          <h2 class="section-title">Why Choose Manasa Dental Care?</h2>
          <p class="section-subtitle">
            We combine attentive care, clean clinical standards, and transparent communication on every visit.
          </p>
        </div>

        <div class="features-grid">
          <!-- Feature 1 -->
          <div class="feature-card reveal">
            <div class="feature-icon" aria-hidden="true">
              <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M16 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/>
                <circle cx="8.5" cy="7" r="4"/>
                <polyline points="17 11 19 13 23 9"/>
              </svg>
            </div>
            <h3 class="feature-title">Experienced Dental Doctor</h3>
            <p class="feature-desc">
              Attentive evaluation and clear guidance so you understand every step of your dental treatment plan.
            </p>
          </div>

          <!-- Feature 2 -->
          <div class="feature-card reveal">
            <div class="feature-icon" aria-hidden="true">
              <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
                <polyline points="9 12 11 14 15 10"/>
              </svg>
            </div>
            <h3 class="feature-title">Hygienic and Sterilised Equipment</h3>
            <p class="feature-desc">
              Clean treatment spaces and properly sterilised dental instruments for every single patient appointment.
            </p>
          </div>

          <!-- Feature 3 -->
          <div class="feature-card reveal">
            <div class="feature-icon" aria-hidden="true">
              <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <circle cx="12" cy="12" r="3"/>
                <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"/>
              </svg>
            </div>
            <h3 class="feature-title">Modern Dental Treatments</h3>
            <p class="feature-desc">
              Updated dental techniques and equipment aimed at making procedures smooth, accurate, and comfortable.
            </p>
          </div>

          <!-- Feature 4 -->
          <div class="feature-card reveal">
            <div class="feature-icon" aria-hidden="true">
              <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/>
              </svg>
            </div>
            <h3 class="feature-title">Patient-Friendly Pricing</h3>
            <p class="feature-desc">
              Honest treatment recommendations with clear cost explanations before any procedure begins.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         F. PATIENT REVIEWS SECTION
         ===================================================================== -->
    <section class="section section-alt" id="reviews">
      <div class="container">
        <div class="section-header reveal">
          <span class="section-eyebrow">Patient Feedback</span>
          <h2 class="section-title">What Our Patients Say</h2>
          <p class="section-subtitle">
            Trusted by families in Moosapet, Kukatpally, and surrounding areas of Hyderabad.
          </p>
        </div>

        <!-- Verified Google Rating Summary -->
        <div class="google-summary-bar reveal">
          <span class="google-stars" style="font-size: 1.1rem;" aria-hidden="true">★★★★★</span>
          <strong>4.9 / 5.0 Google Rating</strong>
          <span style="color: var(--text-muted);">• Based on 186 reviews</span>
        </div>

        <!-- Clear Notice for Sample Placeholders -->
        <div class="sample-notice reveal" role="note">
          <strong>Sample Content Notice:</strong> The three cards below contain placeholder text and must be replaced with genuine, verified patient reviews before publishing the live website.
        </div>

        <div class="reviews-grid">
          <!-- Review Card 1 -->
          <article class="review-card reveal">
            <div>
              <div class="review-card-top">
                <span class="placeholder-tag">[STAR RATING 1]</span>
                <span style="font-size: 0.76rem; color: var(--text-muted); font-weight: 600;">SAMPLE PLACEHOLDER</span>
              </div>
              <div class="review-placeholder-body">
                <strong>[PATIENT REVIEW 1]</strong><br />
                Sample review content to be replaced with a verified patient experience from Google Reviews before going live.
              </div>
            </div>
            <div class="review-author">
              <div class="review-avatar" aria-hidden="true">P1</div>
              <div>
                <div style="font-weight: 600; font-size: 0.92rem;">
                  <span class="placeholder-tag">[PATIENT NAME 1]</span>
                </div>
                <div style="font-size: 0.8rem; color: var(--text-muted);">Sample Patient Placeholder</div>
              </div>
            </div>
          </article>

          <!-- Review Card 2 -->
          <article class="review-card reveal">
            <div>
              <div class="review-card-top">
                <span class="placeholder-tag">[STAR RATING 2]</span>
                <span style="font-size: 0.76rem; color: var(--text-muted); font-weight: 600;">SAMPLE PLACEHOLDER</span>
              </div>
              <div class="review-placeholder-body">
                <strong>[PATIENT REVIEW 2]</strong><br />
                Sample review content to be replaced with a verified patient experience from Google Reviews before going live.
              </div>
            </div>
            <div class="review-author">
              <div class="review-avatar" aria-hidden="true">P2</div>
              <div>
                <div style="font-weight: 600; font-size: 0.92rem;">
                  <span class="placeholder-tag">[PATIENT NAME 2]</span>
                </div>
                <div style="font-size: 0.8rem; color: var(--text-muted);">Sample Patient Placeholder</div>
              </div>
            </div>
          </article>

          <!-- Review Card 3 -->
          <article class="review-card reveal">
            <div>
              <div class="review-card-top">
                <span class="placeholder-tag">[STAR RATING 3]</span>
                <span style="font-size: 0.76rem; color: var(--text-muted); font-weight: 600;">SAMPLE PLACEHOLDER</span>
              </div>
              <div class="review-placeholder-body">
                <strong>[PATIENT REVIEW 3]</strong><br />
                Sample review content to be replaced with a verified patient experience from Google Reviews before going live.
              </div>
            </div>
            <div class="review-author">
              <div class="review-avatar" aria-hidden="true">P3</div>
              <div>
                <div style="font-weight: 600; font-size: 0.92rem;">
                  <span class="placeholder-tag">[PATIENT NAME 3]</span>
                </div>
                <div style="font-size: 0.8rem; color: var(--text-muted);">Sample Patient Placeholder</div>
              </div>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         G. CLINIC GALLERY SECTION
         ===================================================================== -->
    <section class="section" id="gallery">
      <div class="container">
        <div class="section-header reveal">
          <span class="section-eyebrow">Inside Our Clinic</span>
          <h2 class="section-title">Clinic Gallery</h2>
          <p class="section-subtitle">
            A welcoming, clean, and well-organised dental environment at Moosapet X Road.
          </p>
        </div>

        <div class="gallery-grid">
          <!-- Gallery Item 1: Clinic Reception -->
          <!-- REPLACE PHOTO 1: Replace the SVG inside .gallery-placeholder-frame with an actual photo of Clinic Reception -->
          <figure class="gallery-card reveal">
            <div class="gallery-placeholder-frame">
              <span class="gallery-badge">Photo Placeholder 1</span>
              <svg width="88" height="88" viewBox="0 0 24 24" fill="none" stroke="#087F8C" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <rect x="3" y="11" width="18" height="9" rx="2"/>
                <path d="M7 11V7a2 2 0 0 1 2-2h6a2 2 0 0 1 2 2v4"/>
                <line x1="8" y1="15" x2="16" y2="15"/>
              </svg>
              <span class="placeholder-tag" style="margin-top: 10px;">[ADD CLINIC RECEPTION PHOTO]</span>
            </div>
            <figcaption class="gallery-info">
              <div>
                <h3 class="gallery-title">Clinic Reception</h3>
                <p class="gallery-sub">Comfortable waiting area for patients and families</p>
              </div>
            </figcaption>
          </figure>

          <!-- Gallery Item 2: Dental Treatment Room -->
          <!-- REPLACE PHOTO 2: Replace the SVG inside .gallery-placeholder-frame with an actual photo of Dental Treatment Room -->
          <figure class="gallery-card reveal">
            <div class="gallery-placeholder-frame">
              <span class="gallery-badge">Photo Placeholder 2</span>
              <svg width="88" height="88" viewBox="0 0 24 24" fill="none" stroke="#087F8C" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M5 15c2-4 5-5 8-3l5 2"/>
                <rect x="7" y="16" width="6" height="4" rx="1"/>
                <path d="M12 4v4l3 2"/>
              </svg>
              <span class="placeholder-tag" style="margin-top: 10px;">[ADD TREATMENT ROOM PHOTO]</span>
            </div>
            <figcaption class="gallery-info">
              <div>
                <h3 class="gallery-title">Dental Treatment Room</h3>
                <p class="gallery-sub">Private, hygienic clinical consultation suite</p>
              </div>
            </figcaption>
          </figure>

          <!-- Gallery Item 3: Dental Equipment -->
          <!-- REPLACE PHOTO 3: Replace the SVG inside .gallery-placeholder-frame with an actual photo of Dental Equipment -->
          <figure class="gallery-card reveal">
            <div class="gallery-placeholder-frame">
              <span class="gallery-badge">Photo Placeholder 3</span>
              <svg width="88" height="88" viewBox="0 0 24 24" fill="none" stroke="#087F8C" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
                <path d="M9 12l2 2 4-4"/>
              </svg>
              <span class="placeholder-tag" style="margin-top: 10px;">[ADD DENTAL EQUIPMENT PHOTO]</span>
            </div>
            <figcaption class="gallery-info">
              <div>
                <h3 class="gallery-title">Dental Equipment</h3>
                <p class="gallery-sub">Sterilised instruments and modern dental tools</p>
              </div>
            </figcaption>
          </figure>

          <!-- Gallery Item 4: Clinic Interior -->
          <!-- REPLACE PHOTO 4: Replace the SVG inside .gallery-placeholder-frame with an actual photo of Clinic Interior -->
          <figure class="gallery-card reveal">
            <div class="gallery-placeholder-frame">
              <span class="gallery-badge">Photo Placeholder 4</span>
              <svg width="88" height="88" viewBox="0 0 24 24" fill="none" stroke="#087F8C" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/>
                <polyline points="9 22 9 12 15 12 15 22"/>
              </svg>
              <span class="placeholder-tag" style="margin-top: 10px;">[ADD CLINIC INTERIOR PHOTO]</span>
            </div>
            <figcaption class="gallery-info">
              <div>
                <h3 class="gallery-title">Clinic Interior</h3>
                <p class="gallery-sub">Bright, calm, and clean healthcare ambiance</p>
              </div>
            </figcaption>
          </figure>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         H. APPOINTMENT BOOKING FORM (WHATSAPP INTEGRATION)
         ===================================================================== -->
    <section class="section section-alt" id="appointment">
      <div class="container">
        <div class="booking-wrapper reveal">
          <!-- Left Info Column -->
          <div>
            <span class="section-eyebrow" style="background-color: var(--bg-white);">Quick Scheduling</span>
            <h2 class="section-title">Book Your Dental Appointment</h2>
            <p class="section-subtitle">
              Fill in your details and send your appointment request directly to Manasa Dental Care via WhatsApp for quick confirmation.
            </p>

            <ul class="booking-info-list">
              <li>
                <span class="check-circle" aria-hidden="true">✓</span>
                <span>Instant WhatsApp message formatted with your preferred date and treatment</span>
              </li>
              <li>
                <span class="check-circle" aria-hidden="true">✓</span>
                <span>Conveniently located at Moosapet X Road, towards HITEC City</span>
              </li>
              <li>
                <span class="check-circle" aria-hidden="true">✓</span>
                <span>Need urgent help? Call us directly at <strong>081061 28672</strong></span>
              </li>
            </ul>
          </div>

          <!-- Right Form Column -->
          <div class="booking-form-card">
            <form id="appointmentForm" novalidate>
              <div id="formFeedback" class="form-feedback" role="alert" aria-live="polite"></div>

              <div class="form-group">
                <label for="patientName" class="form-label">Patient Name <span>*</span></label>
                <input
                  type="text"
                  id="patientName"
                  name="patientName"
                  class="form-control"
                  placeholder="Enter full name"
                  autocomplete="name"
                  required
                />
                <div class="field-error" id="nameError">Please enter the patient's full name.</div>
              </div>

              <div class="form-group">
                <label for="patientPhone" class="form-label">Phone Number <span>*</span></label>
                <input
                  type="tel"
                  id="patientPhone"
                  name="patientPhone"
                  class="form-control"
                  placeholder="e.g. 9876543210"
                  inputmode="tel"
                  autocomplete="tel"
                  required
                />
                <div class="field-error" id="phoneError">Please enter a valid 10-digit mobile number.</div>
              </div>

              <div class="form-group">
                <label for="appointmentDate" class="form-label">Preferred Appointment Date <span>*</span></label>
                <input
                  type="date"
                  id="appointmentDate"
                  name="appointmentDate"
                  class="form-control"
                  required
                />
                <div class="field-error" id="dateError">Please choose a valid appointment date.</div>
              </div>

              <div class="form-group">
                <label for="treatmentRequired" class="form-label">Treatment Required <span>*</span></label>
                <select id="treatmentRequired" name="treatmentRequired" class="form-control" required>
                  <option value="">-- Select Dental Treatment --</option>
                  <option value="General Dental Checkup">General Dental Checkup</option>
                  <option value="Root Canal Treatment">Root Canal Treatment</option>
                  <option value="Dental Implants">Dental Implants</option>
                  <option value="Braces and Aligners">Braces and Aligners</option>
                  <option value="Teeth Cleaning and Whitening">Teeth Cleaning and Whitening</option>
                  <option value="Fillings and Crowns">Fillings and Crowns</option>
                  <option value="Tooth Extraction">Tooth Extraction</option>
                  <option value="Kids Dentistry">Kids Dentistry</option>
                </select>
                <div class="field-error" id="treatmentError">Please select the treatment required.</div>
              </div>

              <button type="submit" class="btn btn-whatsapp form-submit-btn">
                <!-- WhatsApp Icon SVG -->
                <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                  <path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91C2.13 13.66 2.59 15.36 3.45 16.86L2.05 22L7.3 20.62C8.75 21.41 10.38 21.83 12.04 21.83C17.5 21.83 21.95 17.38 21.95 11.92C21.95 9.27 20.92 6.78 19.05 4.91C17.18 3.03 14.69 2 12.04 2M12.05 3.67C14.25 3.67 16.31 4.53 17.87 6.09C19.42 7.65 20.28 9.72 20.28 11.92C20.28 16.46 16.58 20.15 12.04 20.15C10.56 20.15 9.11 19.76 7.85 19L7.55 18.83L4.43 19.65L5.26 16.61L5.06 16.29C4.24 15 3.8 13.47 3.8 11.91C3.81 7.37 7.5 3.67 12.05 3.67M8.53 7.33C8.37 7.33 8.1 7.39 7.87 7.64C7.65 7.89 7 8.5 7 9.71C7 10.93 7.89 12.1 8 12.27C8.14 12.44 9.76 14.94 12.25 16C12.84 16.27 13.3 16.42 13.66 16.53C14.25 16.72 14.79 16.69 15.22 16.63C15.7 16.56 16.68 16.03 16.89 15.45C17.1 14.87 17.1 14.38 17.04 14.27C16.97 14.17 16.81 14.11 16.56 14C16.31 13.86 15.09 13.26 14.87 13.18C14.64 13.1 14.5 13.06 14.31 13.3C14.15 13.55 13.67 14.11 13.53 14.27C13.38 14.44 13.24 14.46 13 14.34C12.74 14.21 11.94 13.95 11 13.11C10.26 12.45 9.77 11.64 9.62 11.39C9.5 11.15 9.61 11 9.73 10.89C9.84 10.78 10 10.6 10.1 10.45C10.23 10.31 10.27 10.2 10.35 10.04C10.43 9.87 10.39 9.73 10.33 9.61C10.27 9.5 9.77 8.26 9.56 7.77C9.36 7.29 9.16 7.35 9 7.34C8.86 7.34 8.7 7.33 8.53 7.33Z"/>
                </svg>
                Book via WhatsApp
              </button>

              <p class="form-helper-note">
                Clicking the button opens WhatsApp with your pre-filled booking details.
              </p>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         I. CONTACT & LOCATION SECTION
         ===================================================================== -->
    <section class="section" id="contact">
      <div class="container">
        <div class="section-header reveal">
          <span class="section-eyebrow">Visit Our Clinic</span>
          <h2 class="section-title">Contact &amp; Location</h2>
          <p class="section-subtitle">
            Easily accessible on Moosapet X Road towards HITEC City, Hyderabad.
          </p>
        </div>

        <div class="contact-grid">
          <!-- Clinic Information Card -->
          <div class="contact-card reveal">
            <div>
              <h3 style="font-size: 1.35rem; margin-bottom: 4px;">Manasa Dental Care</h3>
              <p style="color: var(--primary); font-weight: 600; margin-bottom: 22px;">మానస డెంటల్ కేర్</p>

              <!-- Address -->
              <div class="contact-item">
                <div class="contact-icon" aria-hidden="true">
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
                    <circle cx="12" cy="10" r="3"/>
                  </svg>
                </div>
                <div>
                  <div class="contact-label">Clinic Address</div>
                  <address class="contact-value" style="font-style: normal;">
                    1st Floor, Shop No. 14, Thummu Murali Patel Complex, 12-5-48, Moosapet X Road, Towards HITEC City, Hyderabad, Telangana – 500018
                  </address>
                </div>
              </div>

              <!-- Phone -->
              <div class="contact-item">
                <div class="contact-icon" aria-hidden="true">
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/>
                  </svg>
                </div>
                <div>
                  <div class="contact-label">Phone Number</div>
                  <div class="contact-value">
                    <a href="tel:+918106128672">081061 28672</a>
                  </div>
                </div>
              </div>

              <!-- Clinic Hours (With Clearly Marked Placeholders) -->
              <div class="contact-item">
                <div class="contact-icon" aria-hidden="true">
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <circle cx="12" cy="12" r="10"/>
                    <polyline points="12 6 12 12 16 14"/>
                  </svg>
                </div>
                <div>
                  <div class="contact-label">Clinic Hours &amp; Working Days</div>
                  <div class="contact-value">
                    <div>Opening Time: <strong>10:00 AM</strong></div>
                    <div>Closing Time: <span class="placeholder-tag">[CLOSING TIME]</span></div>
                    <div style="margin-top: 4px;">Working Days: <span class="placeholder-tag">[DAYS OPEN]</span></div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Action Buttons -->
            <div class="contact-cta-group">
              <a
                href="https://www.google.com/maps/search/?api=1&query=Manasa+Dental+Care+Moosapet+X+Road+Hyderabad+500018"
                target="_blank"
                rel="noopener noreferrer"
                class="btn btn-secondary"
              >
                Get Directions
              </a>
              <a href="tel:+918106128672" class="btn btn-primary">
                Call Clinic
              </a>
              <a
                href="#appointment"
                class="btn btn-whatsapp js-whatsapp-direct"
              >
                WhatsApp
              </a>
            </div>
          </div>

          <!-- Responsive Embedded Google Map -->
          <div class="map-card reveal">
            <iframe
              title="Map showing Manasa Dental Care at Moosapet X Road, Hyderabad"
              src="https://maps.google.com/maps?q=Moosapet%20X%20Road,%20Hyderabad,%20Telangana%20500018&t=&z=16&ie=UTF8&iwloc=&output=embed"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- =====================================================================
       J. FOOTER
       ===================================================================== -->
  <footer class="site-footer">
    <div class="container">
      <div class="footer-grid">
        <!-- Brand Column -->
        <div>
          <div class="footer-brand-name">Manasa Dental Care</div>
          <div class="footer-brand-telugu">మానస డెంటల్ కేర్</div>
          <p class="footer-tagline">
            Gentle, patient-friendly dental care for families in Moosapet and nearby Hyderabad communities.
          </p>
        </div>

        <!-- Quick Navigation Links -->
        <div>
          <h4 class="footer-heading">Quick Links</h4>
          <ul class="footer-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#services">Dental Services</a></li>
            <li><a href="#about">About the Doctor</a></li>
            <li><a href="#reviews">Patient Reviews</a></li>
            <li><a href="#gallery">Clinic Gallery</a></li>
            <li><a href="#appointment">Book Appointment</a></li>
            <li><a href="#contact">Contact &amp; Location</a></li>
          </ul>
        </div>

        <!-- Contact Details -->
        <div>
          <h4 class="footer-heading">Clinic Contact</h4>
          <p class="footer-contact-text">
            <strong>Address:</strong><br />
            1st Floor, Shop No. 14, Thummu Murali Patel Complex, 12-5-48, Moosapet X Road, Towards HITEC City, Hyderabad, Telangana – 500018
          </p>
          <p class="footer-contact-text">
            <strong>Phone:</strong> <a href="tel:+918106128672">081061 28672</a>
          </p>
          <p class="footer-contact-text">
            <strong>Hours:</strong> 10:00 AM – [CLOSING TIME] ([DAYS OPEN])
          </p>
        </div>
      </div>

      <div class="footer-bottom">
        <span>© 2026 Manasa Dental Care. All Rights Reserved.</span>
        <span>Moosapet X Road, Hyderabad – 500018</span>
      </div>
    </div>
  </footer>

  <!-- =====================================================================
       FLOATING WHATSAPP BUTTON (ALL SCREEN SIZES)
       ===================================================================== -->
  <a
    href="#appointment"
    class="floating-whatsapp js-whatsapp-direct"
    aria-label="Chat with Manasa Dental Care on WhatsApp"
  >
