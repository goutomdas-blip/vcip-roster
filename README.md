<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VCIP Roster All-in-One</title>

  <!-- Typography: Inter for accessible UI + Instrument Serif for the Published Roster board -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS (Class-based dark mode synced with the theme toggle) -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
            serif: ['"Instrument Serif"', 'Georgia', 'serif']
          }
        }
      }
    };
  </script>

  <!-- React 18 UMD & Pinned Babel Standalone v7 (classic JSX runtime) -->
  <script crossorigin src="https://unpkg.com/react@18.3.1/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18.3.1/umd/react-dom.production.min.js"></script>
  <script src="https://unpkg.com/@babel/standalone@7.24.7/babel.min.js"></script>

  <!-- Published Team Roster Snapshot (updated automatically via Admin -> Publish to Team) -->
  <script id="vcip-published-snapshot">
    (function () {
      function addDays(iso, n) {
        var p = iso.split('-');
        var d = new Date(Date.UTC(+p[0], +p[1] - 1, +p[2] + n));
        return d.getUTCFullYear() + '-' + String(d.getUTCMonth() + 1).padStart(2, '0') + '-' + String(d.getUTCDate()).padStart(2, '0');
      }
      function put(target, startIso, str) {
        var arr = str.trim().split(/\s+/);
        for (var i = 0; i < arr.length; i++) {
          var t = arr[i];
          if (t && t !== '-' && t !== '_') target[addDays(startIso, i)] = t;
        }
      }
      var cells = {
        RZP8163: {}, RZP8221: {}, RZP8217: {}, RZP8730: {},
        RZP8790: {}, RZP8787: {}, RZP8800: {}
      };
      // RZP8163 — Neelam Kumari (08-Dec-2025 to 26-Jul-2026)
      put(cells.RZP8163, '2025-12-08', [
        'P P P P P WO WO', 'P P P P P WO WO', 'P P P MH P WO WO', 'P P P MH PL WO WO',
        'PL P P P P WO WO', 'P P P P WO WO P', 'P P P P WO WO P', 'MH P P P P WO WO',
        'P P P P P WO WO', 'P P P P P WO WO', 'P P P WO WO P P', 'P P P WO WO P P',
        'P P MH P P WO WO', 'P P P P P WO WO', 'P P P MH PL WO WO', 'WO P P P P P WO',
        'WO P P P P P WO', 'P P P P P WO WO', 'WO P P P P P WO', 'P P P P P WO WO',
        'P P P P MH WO WO', 'P P P P P WO WO', 'PL PL PL PL PL WO WO', 'PL PL PL PL PL WO WO',
        'PL PL WO WO P P P', 'P P P WO WO P P', 'P P P P P WO WO', 'P P WO WO P P P',
        'P P P P WO WO P', 'PL P P P P WO WO', 'P P P P P WO WO', 'WO P P P P P WO',
        'P P P P WO WO P'
      ].join(' '));
      // RZP8163 — Neelam Kumari (27-Jul-2026 to 03-Jan-2027)
      put(cells.RZP8163, '2026-07-27', [
        'M M M C C WO WO', 'M M WO WO C M C', 'M WO C C M MH WO', 'PL M C M C WO WO',
        'WO M C M OH WO M', 'M C M M OH WO WO', 'M C WO WO M M C', 'MH M C M C WO WO',
        'PL PL PL C M WO WO', 'C WO WO C MH M M', 'M C M M C WO WO', 'M C M WO WO C M',
        'M M MH C M WO WO', 'C M M WO WO M C', 'M C M C M WO WO', 'MH WO C M M M WO',
        'WO C M M C M WO', 'M M M C M WO WO', 'PL PL PL PL PL WO WO', 'PL PL PL PL PL WO WO',
        'WO WO SL SL SL SL SL', 'C C C WO MH WO C', 'C C C C MH WO WO'
      ].join(' '));
      // RZP8221 — Shivani J (22-Dec-2025 to 26-Jul-2026)
      put(cells.RZP8221, '2025-12-22', [
        'TR TR TR MH TR WO WO', 'TR P P MH P WO WO', 'P P P P WO P WO', 'P P P P P WO WO',
        'P P P WO WO P P', 'MH WO WO P P P P', 'P P WO WO P P P', 'P P PL WO WO P P',
        'P P P P P WO WO', 'P P P P P WO WO', 'P P MH P P WO WO', 'WO WO P P P P P',
        'WO WO P P P P P', 'P P WO WO P P P', 'P P P P P WO WO', 'P P P P P WO WO',
        'P P WO WO P P P', 'P WO WO P P P P', 'P P P P MH WO WO', 'PL PL PL PL PL WO WO',
        'P P P WO WO P P', 'P P P P P WO WO', 'P P P WO P P WO', 'WO WO P P P P P',
        'P P WO WO P P P', 'P P P P P WO WO', 'P P P WO WO P P', 'P P WO WO P P P',
        'P P P P P WO WO', 'P P P P P WO WO', 'P P P P P WO WO'
      ].join(' '));
      // RZP8221 — Shivani J (27-Jul-2026 to 03-Jan-2027)
      put(cells.RZP8221, '2026-07-27', [
        'M M C WO WO M C', 'M M C C M WO WO', 'M C WO WO C MH M', 'M WO WO M C M C',
        'M C WO WO OH M M', 'C M C M M WO WO', 'C M C WO WO M M', 'MH C C M M WO WO',
        'C M M PL PL WO WO', 'M C M C MH WO WO', 'M C WO WO M C M', 'M C M WO WO M C',
        'C OH M M M WO WO', 'M C C M WO WO M', 'WO C M M C M WO', 'MH M C M M WO WO',
        'M M C M WO WO C', 'M C M M WO WO C', 'WO WO C M M M M', 'WO C M SL M M WO',
        'C M C M C WO WO', 'C M WO WO MH C M', 'C M C M MH WO WO'
      ].join(' '));
      // RZP8217 — Goutom Das (22-Dec-2025 to 26-Jul-2026)
      put(cells.RZP8217, '2025-12-22', [
        'TR TR TR MH TR WO WO', 'TR P P MH P WO WO', 'P P P P P WO WO', 'P WO WO OH P P P',
        'P WO WO P P P P', 'MH WO P P P P WO', 'WO P P P P P WO', 'WO WO P P P P P',
        'P WO WO P P P P', 'WO WO P P P P P', 'P WO P P P WO P', 'P WO WO P P P P',
        'P P P MH P WO WO', 'WO WO P P P P P', 'P P P P WO WO P', 'P WO WO P P P P',
        'P P P P WO WO PL', 'P P P WO WO P P', 'P WO WO P P P P', 'WO P P P P P WO',
        'P P P P P WO WO', 'P P WO WO P P P', 'P P P P P WO WO', 'P P P P P WO WO',
        'WO WO P P P P P', 'PL PL PL PL P WO WO', 'WO P P P P P WO', 'P P P P P WO WO',
        'P P P WO WO P P', 'P WO WO P P P P', 'P P WO WO P P P'
      ].join(' '));
      // RZP8217 — Goutom Das (27-Jul-2026 to 03-Jan-2027; _ keeps blank cell on 09-Sep-2026)
      put(cells.RZP8217, '2026-07-27', [
        'C C M M M WO WO', 'C C M WO WO M M', 'M M M C WO MH WO', 'PL PL PL PL PL WO WO',
        'PL PL PL PL PL WO WO', 'M M WO WO C M C', 'WO M _ M C C WO', 'M C WO WO C M M',
        'C M M WO WO C M', 'WO WO C M MH C M', 'M M C C M WO WO', 'C WO WO C M M M',
        'PL M C M M WO WO', 'WO SL M M M C WO', 'C M C M PL WO WO', 'MH WO WO C C M M',
        'M C WO WO M C M', 'C M WO WO C M M', 'M C M M M WO WO', 'M M M M WO WO C',
        'M C M SL WO WO C', 'M C M C M WO WO', 'WO M M M C C WO'
      ].join(' '));
      // RZP8730 — Parmita Kar (13-Jul-2026 to 26-Jul-2026)
      put(cells.RZP8730, '2026-07-13', [
        'TR TR TR TR TR WO WO', 'P P P P P WO WO'
      ].join(' '));
      // RZP8730 — Parmita Kar (27-Jul-2026 to 03-Jan-2027)
      put(cells.RZP8730, '2026-07-27', [
        'M M M M M WO WO', 'M M M M WO WO M', 'M M M WO WO MH M', 'M M M WO WO M M',
        'M M M M M WO WO', 'WO M M M M M WO', 'M M M M M WO WO', 'MH M M WO WO M M',
        'M M M SL WO WO M', 'M M M M MH WO WO', 'WO M M M M M WO', 'M M M M M WO WO',
        'PL OH MH PL PL WO WO', 'PL PL PL PL PL WO WO', 'M M M WO WO M M', 'MH C M WO WO C M',
        'WO M M M C WO M', 'C M M C M WO WO', 'M M WO WO M M C', 'M M M WO WO C M',
        'C M C PL PL WO WO', 'C M C M C WO WO', 'M C M WO MH WO C'
      ].join(' '));
      // RZP8790 — Biswamohan Pati (07-Dec-2026 to 03-Jan-2027)
      put(cells.RZP8790, '2026-12-07', [
        'M M M WO WO M M', 'M M M M M WO WO', 'WO SL M M M M WO', 'M M WO WO M M M'
      ].join(' '));
      // RZP8787 — Anushka Singh (07-Dec-2026 to 03-Jan-2027)
      put(cells.RZP8787, '2026-12-07', [
        'M M WO WO M M M', 'M M WO WO M M M', 'WO WO M M MH M M', 'M M M M MH WO WO'
      ].join(' '));
      // RZP8800 — Adityaraj Naik (07-Dec-2026 to 03-Jan-2027)
      put(cells.RZP8800, '2026-12-07', [
        'M M M M M WO WO', 'M M M WO WO M M', 'M M WO WO MH M M', 'M WO WO M M M M'
      ].join(' '));

      window.__VCIP_SNAPSHOT__ = {
        version: 1798096320000,
        publishedAt: '24/12/2026 12:42 IST',
        publishedBy: 'Admin',
        lastSyncStr: 'Published · 24/12/2026 12:42 IST',
        agents: [
          { empId: 'RZP6291', empName: 'Abhishek Sharma R', email: 'abhishek.sharma@razorpay.com', isAdmin: true, inRoster: false },
          { empId: 'RZP8163', empName: 'Neelam Kumari', email: 'neelam.kumari@razorpay.com', isAdmin: false, inRoster: true },
          { empId: 'RZP8221', empName: 'Shivani J', email: 'shivani.j@razorpay.com', isAdmin: false, inRoster: true },
          { empId: 'RZP8217', empName: 'Goutom Das', email: 'goutom.das@razorpay.com', isAdmin: true, inRoster: true },
          { empId: 'RZP8730', empName: 'Parmita Kar', email: 'parmita.kar@razorpay.com', isAdmin: false, inRoster: true },
          { empId: 'RZP8790', empName: 'Biswamohan Pati', email: 'biswamohan.pati@razorpay.com', isAdmin: false, inRoster: true },
          { empId: 'RZP8787', empName: 'Anushka Singh', email: 'anushka.singh@razorpay.com', isAdmin: false, inRoster: true },
          { empId: 'RZP8800', empName: 'Adityaraj Naik', email: 'adityaraj.naik@razorpay.com', isAdmin: false, inRoster: true }
        ],
        cells: cells
      };
    })();
  </script>

  <!-- Accessible theme styles, aurora backgrounds, rainbow ribbon, and flat shift pills -->
  <style>
    :root { color-scheme: light; }
    html.dark { color-scheme: dark; }

    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      margin: 0;
      min-height: 100vh;
      overflow-x: hidden;
      background-color: #f4f6fc;
      background-image:
        radial-gradient(at 8% 8%, rgba(99, 102, 241, 0.14) 0px, transparent 48%),
        radial-gradient(at 92% 6%, rgba(16, 185, 129, 0.13) 0px, transparent 45%),
        radial-gradient(at 85% 92%, rgba(244, 63, 94, 0.10) 0px, transparent 46%),
        radial-gradient(at 10% 88%, rgba(245, 158, 11, 0.12) 0px, transparent 48%);
      background-attachment: fixed;
      color: #0f172a;
      -webkit-font-smoothing: antialiased;
    }

    html.dark body {
      background-color: #070b14;
      background-image:
        radial-gradient(at 10% 10%, rgba(79, 70, 229, 0.18) 0px, transparent 45%),
        radial-gradient(at 90% 8%, rgba(14, 165, 233, 0.13) 0px, transparent 44%),
        radial-gradient(at 80% 90%, rgba(168, 85, 247, 0.11) 0px, transparent 46%),
        radial-gradient(at 15% 85%, rgba(16, 185, 129, 0.10) 0px, transparent 46%);
      color: #f1f5f9;
    }

    /* Large text accessibility mode (A+ toggle) */
    html.text-scale-lg { font-size: 17.5px; }

    /* Top rainbow accent ribbon */
    .rainbow-bar {
      height: 4px;
      background: linear-gradient(90deg, #6366f1 0%, #0ea5e9 25%, #10b981 50%, #f59e0b 75%, #ef4444 100%);
    }

    /* Subtle dot-grid texture for the Home showcase hero */
    .hero-dot-grid {
      background-image: radial-gradient(rgba(99, 102, 241, 0.18) 1px, transparent 1px);
      background-size: 22px 22px;
    }
    html.dark .hero-dot-grid {
      background-image: radial-gradient(rgba(148, 163, 184, 0.12) 1px, transparent 1px);
    }

    /* Portal-style midnight-blue weekly strip banner */
    .portal-strip-bg {
      background: linear-gradient(135deg, #0b1630 0%, #0d1d42 52%, #071024 100%);
    }

    /* Sleek arrow-free flat pill select for Published Roster cells */
    .shift-pill-select {
      -webkit-appearance: none;
      -moz-appearance: none;
      appearance: none;
      text-align: center;
      text-align-last: center;
      cursor: pointer;
    }
    .shift-pill-select::-ms-expand { display: none; }

    /* High-visibility keyboard focus rings */
    button:focus-visible, input:focus-visible, select:focus-visible, textarea:focus-visible {
      outline: 2px solid #6366f1;
      outline-offset: 2px;
    }

    /* Smooth thin scrollbars for wide roster/calendar tables */
    .nice-scroll::-webkit-scrollbar { height: 8px; width: 8px; }
    .nice-scroll::-webkit-scrollbar-track { background: transparent; }
    .nice-scroll::-webkit-scrollbar-thumb { background: rgba(100, 116, 139, 0.35); border-radius: 9999px; }
    .nice-scroll::-webkit-scrollbar-thumb:hover { background: rgba(100, 116, 139, 0.55); }

    /* Subtle float animation for Home hero glow orbs */
    @keyframes softFloat {
      0%, 100% { transform: translateY(0px) scale(1); }
      50% { transform: translateY(-10px) scale(1.03); }
    }
    .orb-float { animation: softFloat 9s ease-in-out infinite; }
    .orb-float-slow { animation: softFloat 13s ease-in-out infinite reverse; }

    @media (prefers-reduced-motion: reduce) {
      .orb-float, .orb-float-slow { animation: none; }
      * { transition-duration: 0.01ms !important; }
    }
  </style>
</head>
<body>
  <div id="root"></div>

  <script type="text/babel" data-presets="react">
    /* =========================================================================
       VCIP Roster All-in-One — Complete Self-Contained Application
       ========================================================================= */
    const { useState, useEffect, useMemo, useCallback, useRef } = React;

    /* =========================================================================
       1. STORAGE KEYS & APPLICATION CONSTANTS
       ========================================================================= */
    const STORAGE_KEYS = {
      AGENTS: 'vcip_book_agents_v1',
      CELLS: 'vcip_book_cells_v1',
      REQUESTS: 'vcip_book_requests_v1',
      PASSCODE: 'vcip_book_passcode_v1',
      LOGO: 'vcip_book_logo_v1',
      SHEET_URL: 'vcip_book_sheet_url_v1',
      AUTO_SYNC: 'vcip_book_auto_sync_v1',
      LAST_SYNC: 'vcip_book_last_sync_v1',
      MIDNIGHT_AUTO_SYNC: 'vcip_book_midnight_autosync_v1',
      LAST_MIDNIGHT_SYNC: 'vcip_book_last_midnight_sync_v1',
      THEME: 'vcip_book_theme_v1',
      TEXT_LG: 'vcip_book_text_lg_v1',
      PLAN_MIN_HC: 'vcip_book_plan_min_hc_v1',
      PLAN_SPLIT_MODE: 'vcip_book_plan_split_mode_v1',
      PLAN_HC_SPLIT_RULES: 'vcip_book_plan_hc_split_rules_v1',
      PLAN_WO_PATTERN: 'vcip_book_plan_wo_pattern_v1',
      ROSTER_DRAFTS: 'vcip_book_roster_drafts_v1',
      SELECTED_DRAFT_ID: 'vcip_book_selected_draft_v1',
      APPLIED_DRAFT_ID: 'vcip_book_applied_draft_v1',
      AGENT_SESSION_EMAIL: 'vcip_book_agent_session_email_v1',
      ADMIN_SESSION_KEY: 'vcip_book_admin_session_key_v1',
      TOPPED_UP: 'vcip_book_topped_up_20261221_v1',
      HOLIDAYS: 'vcip_book_holidays_v1',
      PLAN_WKND_AUTO_CAPTURE: 'vcip_book_plan_wknd_auto_capture_v1',
      PLAN_WKND_MIN_HC: 'vcip_book_plan_wknd_min_hc_v1',
      PLAN_WKND_MAX_HC: 'vcip_book_plan_wknd_max_hc_v1',
      PLAN_AUTO_CAPTURE_SCOPE: 'vcip_book_plan_auto_capture_scope_v1',
      PLAN_HOLIDAY_MODE: 'vcip_book_plan_holiday_mode_v1',
      PLAN_HOLIDAY_MIN_HC: 'vcip_book_plan_holiday_min_hc_v1',
      SNAPSHOT_VERSION: 'vcip_book_snapshot_version_v1',
      BUILD_REFRESH: 'vcip_book_build_refresh_20261224_v4'
    };

    // Permanently removed Emp IDs & names — stripped from every legacy cache
    const REMOVED_EMP_IDS = new Set(['RZP8090', 'RZP8248', 'RZP8721']);
    const REMOVED_EMP_NAMES = new Set(['shashank b n', 'vanshika malhan', 'sinchana h s']);

    const DEFAULT_SHARED_PASSCODE = 'VCIP@1234';
    const AVAILABLE_YEARS = [2025, 2026, 2027, 2028];
    const MONTH_NAMES = [
      'January', 'February', 'March', 'April', 'May', 'June',
      'July', 'August', 'September', 'October', 'November', 'December'
    ];
    const MONTH_SHORT = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];
    const DAY_SHORT = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'];

    const AVATAR_GRADIENTS = [
      'from-indigo-500 to-violet-600',
      'from-emerald-500 to-teal-600',
      'from-sky-500 to-blue-600',
      'from-amber-500 to-orange-600',
      'from-rose-500 to-pink-600',
      'from-fuchsia-500 to-purple-600',
      'from-cyan-500 to-emerald-600',
      'from-violet-500 to-indigo-600'
    ];

    // Shift metadata — Maker (emerald), Checker (amber), SL (red), PL (yellow)
    const SHIFT_META = {
      M: {
        code: 'M',
        label: 'Maker',
        shortLabel: 'Maker',
        dot: 'bg-emerald-500',
        badgeLight: 'bg-emerald-50 text-emerald-900 border-emerald-200',
        badgeDark: 'bg-emerald-500/20 text-emerald-200 border-emerald-500/40',
        pillBg: 'bg-emerald-100 text-emerald-950 border-emerald-300',
        pillBgDark: 'bg-emerald-200 text-emerald-950 border-emerald-300'
      },
      P: {
        code: 'P',
        label: 'Present (Maker)',
        shortLabel: 'Maker',
        dot: 'bg-emerald-500',
        badgeLight: 'bg-emerald-50 text-emerald-900 border-emerald-200',
        badgeDark: 'bg-emerald-500/20 text-emerald-200 border-emerald-500/40',
        pillBg: 'bg-emerald-100 text-emerald-950 border-emerald-300',
        pillBgDark: 'bg-emerald-200 text-emerald-950 border-emerald-300'
      },
      C: {
        code: 'C',
        label: 'Checker',
        shortLabel: 'Checker',
        dot: 'bg-amber-500',
        badgeLight: 'bg-amber-50 text-amber-900 border-amber-200',
        badgeDark: 'bg-amber-500/20 text-amber-200 border-amber-500/40',
        pillBg: 'bg-amber-100 text-amber-950 border-amber-300',
        pillBgDark: 'bg-amber-200 text-amber-950 border-amber-300'
      },
      WO: {
        code: 'WO',
        label: 'Week Off',
        shortLabel: 'WO',
        dot: 'bg-slate-400',
        badgeLight: 'bg-slate-100 text-slate-700 border-slate-200',
        badgeDark: 'bg-slate-700/60 text-slate-200 border-slate-600',
        pillBg: 'bg-slate-100 text-slate-700 border-slate-300',
        pillBgDark: 'bg-slate-200 text-slate-900 border-slate-300'
      },
      SL: {
        code: 'SL',
        label: 'Sick Leave',
        shortLabel: 'SL',
        dot: 'bg-red-500',
        badgeLight: 'bg-red-50 text-red-800 border-red-200',
        badgeDark: 'bg-red-500/25 text-red-200 border-red-500/45',
        pillBg: 'bg-red-100 text-red-900 border-red-300',
        pillBgDark: 'bg-red-200 text-red-950 border-red-300'
      },
      PL: {
        code: 'PL',
        label: 'Privilege Leave',
        shortLabel: 'PL',
        dot: 'bg-yellow-500',
        badgeLight: 'bg-yellow-100 text-yellow-950 border-yellow-300',
        badgeDark: 'bg-yellow-400/25 text-yellow-200 border-yellow-400/50',
        pillBg: 'bg-yellow-200 text-yellow-950 border-yellow-400',
        pillBgDark: 'bg-yellow-200 text-yellow-950 border-yellow-400'
      },
      TR: {
        code: 'TR',
        label: 'Training',
        shortLabel: 'TR',
        dot: 'bg-sky-500',
        badgeLight: 'bg-sky-50 text-sky-900 border-sky-200',
        badgeDark: 'bg-sky-500/20 text-sky-200 border-sky-500/40',
        pillBg: 'bg-sky-100 text-sky-950 border-sky-300',
        pillBgDark: 'bg-sky-200 text-sky-950 border-sky-300'
      },
      HD: {
        code: 'HD',
        label: 'Half Day',
        shortLabel: 'HD',
        dot: 'bg-orange-500',
        badgeLight: 'bg-orange-50 text-orange-900 border-orange-200',
        badgeDark: 'bg-orange-500/20 text-orange-200 border-orange-500/40',
        pillBg: 'bg-orange-100 text-orange-950 border-orange-300',
        pillBgDark: 'bg-orange-200 text-orange-950 border-orange-300'
      },
      MH: {
        code: 'MH',
        label: 'Mandatory Holiday',
        shortLabel: 'MH',
        dot: 'bg-purple-500',
        badgeLight: 'bg-purple-50 text-purple-900 border-purple-200',
        badgeDark: 'bg-purple-500/20 text-purple-200 border-purple-500/40',
        pillBg: 'bg-purple-100 text-purple-950 border-purple-300',
        pillBgDark: 'bg-purple-200 text-purple-950 border-purple-300'
      },
      OH: {
        code: 'OH',
        label: 'Optional Holiday',
        shortLabel: 'OH',
        dot: 'bg-fuchsia-500',
        badgeLight: 'bg-fuchsia-50 text-fuchsia-900 border-fuchsia-200',
        badgeDark: 'bg-fuchsia-500/20 text-fuchsia-200 border-fuchsia-500/40',
        pillBg: 'bg-fuchsia-100 text-fuchsia-950 border-fuchsia-300',
        pillBgDark: 'bg-fuchsia-200 text-fuchsia-950 border-fuchsia-300'
      }
    };

    const SHIFT_CODES_ORDER = ['M', 'C', 'WO', 'SL', 'PL', 'TR', 'HD', 'MH', 'OH', 'P'];

    const DRAFT_SCOPE_OPTIONS = [
      { id: '1', label: '1 Week' },
      { id: '2', label: '2 Weeks' },
      { id: '3', label: '3 Weeks' },
      { id: '4', label: '4 Weeks' },
      { id: 'MONTH', label: 'Whole Month' }
    ];

    const DRAFT_VARIANTS = [
      { idx: 0, label: 'Draft 1', strategyName: 'Balanced Rotation', description: 'Evenly rotates 2 Week Offs across all 7 days with fair Checker duty.' },
      { idx: 1, label: 'Draft 2', strategyName: 'Weekday Off Priority', description: 'Biases Week Offs to Mon–Fri to keep extra support over busy weekends.' },
      { idx: 2, label: 'Draft 3', strategyName: 'Weekend Off Priority', description: 'Prioritizes Sat/Sun Week Off rotation while honoring Auto-Capture HC limits.' },
      { idx: 3, label: 'Draft 4', strategyName: 'Reverse Order', description: 'Reverses agent pairing sequence for an alternative Checker & WO rotation.' }
    ];

    // Default Maker/Checker HC split rules: HC 6 -> 4M/2C, HC 5 -> 4M/1C, <=4 HC -> 1C
    const DEFAULT_HC_SPLIT_RULES = {
      1: { hc: 1, makers: 0, checkers: 1 },
      2: { hc: 2, makers: 1, checkers: 1 },
      3: { hc: 3, makers: 2, checkers: 1 },
      4: { hc: 4, makers: 3, checkers: 1 },
      5: { hc: 5, makers: 4, checkers: 1 },
      6: { hc: 6, makers: 4, checkers: 2 },
      7: { hc: 7, makers: 5, checkers: 2 },
      8: { hc: 8, makers: 6, checkers: 2 }
    };

    // Built-in 2026 & 2027 Karnataka / India Mandatory (MH) and Optional (OH) Holidays
    const BUILTIN_KARNATAKA_HOLIDAYS = [
      // 2026
      { iso: '2026-01-01', name: "New Year's Day", type: 'OH', source: 'Karnataka/India' },
      { iso: '2026-01-14', name: 'Makar Sankranti', type: 'OH', source: 'Karnataka/India' },
      { iso: '2026-01-26', name: 'Republic Day', type: 'MH', source: 'Karnataka/India' },
      { iso: '2026-02-15', name: 'Maha Shivaratri', type: 'OH', source: 'Karnataka/India' },
      { iso: '2026-03-04', name: 'Holi', type: 'OH', source: 'Karnataka/India' },
      { iso: '2026-03-19', name: 'Ugadi', type: 'MH', source: 'Karnataka/India' },
      { iso: '2026-03-21', name: 'Eid-ul-Fitr (Ramzan)', type: 'MH', source: 'Karnataka/India' },
      { iso: '2026-04-03', name: 'Good Friday', type: 'OH', source: 'Karnataka/India' },
      { iso: '2026-04-14', name: 'Dr. B.R. Ambedkar Jayanti', type: 'OH', source: 'Karnataka/India' },
      { iso: '2026-05-01', name: 'May Day / Labour Day', type: 'MH', source: 'Karnataka/India' },
      { iso: '2026-05-27', name: 'Bakrid (Eid-ul-Adha)', type: 'OH', source: 'Karnataka/India' },
      { iso: '2026-08-15', name: 'Independence Day', type: 'MH', source: 'Karnataka/India' },
      { iso: '2026-08-26', name: 'Onam', type: 'OH', source: 'Karnataka/India' },
      { iso: '2026-09-14', name: 'Ganesh Chaturthi', type: 'MH', source: 'Karnataka/India' },
      { iso: '2026-10-02', name: 'Gandhi Jayanti', type: 'MH', source: 'Karnataka/India' },
      { iso: '2026-10-20', name: 'Maha Navami / Ayudha Puja', type: 'MH', source: 'Karnataka/India' },
      { iso: '2026-10-21', name: 'Vijayadashami (Dussehra)', type: 'OH', source: 'Karnataka/India' },
      { iso: '2026-11-01', name: 'Kannada Rajyotsava', type: 'MH', source: 'Karnataka/India' },
      { iso: '2026-11-08', name: 'Diwali (Deepavali)', type: 'MH', source: 'Karnataka/India' },
      { iso: '2026-11-24', name: 'Guru Nanak Jayanti', type: 'OH', source: 'Karnataka/India' },
      { iso: '2026-12-24', name: 'Christmas Eve', type: 'OH', source: 'Karnataka/India' },
      { iso: '2026-12-25', name: 'Christmas Day', type: 'MH', source: 'Karnataka/India' },
      // 2027
      { iso: '2027-01-01', name: "New Year's Day", type: 'OH', source: 'Karnataka/India' },
      { iso: '2027-01-15', name: 'Makar Sankranti', type: 'OH', source: 'Karnataka/India' },
      { iso: '2027-01-26', name: 'Republic Day', type: 'MH', source: 'Karnataka/India' },
      { iso: '2027-03-06', name: 'Maha Shivaratri', type: 'OH', source: 'Karnataka/India' },
      { iso: '2027-03-10', name: 'Eid-ul-Fitr (Ramzan)', type: 'MH', source: 'Karnataka/India' },
      { iso: '2027-03-22', name: 'Holi', type: 'OH', source: 'Karnataka/India' },
      { iso: '2027-03-26', name: 'Good Friday', type: 'OH', source: 'Karnataka/India' },
      { iso: '2027-04-07', name: 'Ugadi', type: 'MH', source: 'Karnataka/India' },
      { iso: '2027-04-14', name: 'Dr. B.R. Ambedkar Jayanti', type: 'OH', source: 'Karnataka/India' },
      { iso: '2027-05-01', name: 'May Day / Labour Day', type: 'MH', source: 'Karnataka/India' },
      { iso: '2027-05-17', name: 'Bakrid (Eid-ul-Adha)', type: 'OH', source: 'Karnataka/India' },
      { iso: '2027-08-15', name: 'Independence Day', type: 'MH', source: 'Karnataka/India' },
      { iso: '2027-09-04', name: 'Ganesh Chaturthi', type: 'MH', source: 'Karnataka/India' },
      { iso: '2027-10-02', name: 'Gandhi Jayanti', type: 'MH', source: 'Karnataka/India' },
      { iso: '2027-10-09', name: 'Ayudha Puja / Maha Navami', type: 'MH', source: 'Karnataka/India' },
      { iso: '2027-10-10', name: 'Vijayadashami (Dussehra)', type: 'OH', source: 'Karnataka/India' },
      { iso: '2027-10-29', name: 'Diwali (Deepavali)', type: 'MH', source: 'Karnataka/India' },
      { iso: '2027-11-01', name: 'Kannada Rajyotsava', type: 'MH', source: 'Karnataka/India' },
      { iso: '2027-12-24', name: 'Christmas Eve', type: 'OH', source: 'Karnataka/India' },
      { iso: '2027-12-25', name: 'Christmas Day', type: 'MH', source: 'Karnataka/India' }
    ];

    /* =========================================================================
       2. GENERAL, DATE, IST & CLIPBOARD HELPERS
       ========================================================================= */
    function pad2(n) {
      return String(Math.floor(Number(n) || 0)).padStart(2, '0');
    }

    function hashString(str) {
      const s = String(str || 'vcip');
      let h = 0;
      for (let i = 0; i < s.length; i++) {
        h = ((h << 5) - h + s.charCodeAt(i)) | 0;
      }
      return Math.abs(h);
    }

    function getInitials(name) {
      const parts = String(name || 'A').trim().split(/\s+/).filter(Boolean);
      if (!parts.length) return 'A';
      if (parts.length === 1) return parts[0].slice(0, 2).toUpperCase();
      return (parts[0][0] + parts[parts.length - 1][0]).toUpperCase();
    }

    function safeParseJson(raw, fallback) {
      if (!raw || typeof raw !== 'string') return fallback;
      try {
        const parsed = JSON.parse(raw);
        return parsed === null || parsed === undefined ? fallback : parsed;
      } catch (e) {
        return fallback;
      }
    }

    function copyTextSafe(text) {
      try {
        const ta = document.createElement('textarea');
        ta.value = String(text || '');
        ta.setAttribute('readonly', '');
        ta.style.position = 'fixed';
        ta.style.top = '-9999px';
        ta.style.left = '-9999px';
        document.body.appendChild(ta);
        ta.select();
        ta.setSelectionRange(0, ta.value.length);
        const ok = document.execCommand('copy');
        document.body.removeChild(ta);
        return ok;
      } catch (e) {
        return false;
      }
    }

    // Current date/time converted strictly to IST (UTC+5:30)
    function getIstDateParts(dateObj = new Date()) {
      const utcMs = dateObj.getTime();
      const istMs = utcMs + 330 * 60 * 1000;
      const d = new Date(istMs);
      const year = d.getUTCFullYear();
      const month = d.getUTCMonth() + 1;
      const day = d.getUTCDate();
      const hours = d.getUTCHours();
      const mins = d.getUTCMinutes();
      const secs = d.getUTCSeconds();
      const dow = d.getUTCDay();
      const iso = `${year}-${pad2(month)}-${pad2(day)}`;
      const dmy = `${pad2(day)}/${pad2(month)}/${year}`;
      const timeStr = `${pad2(hours)}:${pad2(mins)}:${pad2(secs)}`;
      let greeting = 'Good evening';
      if (hours < 12) greeting = 'Good morning';
      else if (hours < 17) greeting = 'Good afternoon';
      return { iso, dmy, timeStr, year, month, day, dow, greeting };
    }

    function getMsUntilNextIstMidnight() {
      const nowMs = Date.now();
      const istOffset = 330 * 60 * 1000;
      const istNow = new Date(nowMs + istOffset);
      const nextMidnightIstUtc = Date.UTC(
        istNow.getUTCFullYear(),
        istNow.getUTCMonth(),
        istNow.getUTCDate() + 1,
        0, 0, 2
      ) - istOffset;
      return Math.max(5000, nextMidnightIstUtc - nowMs);
    }

    function parseIsoUtc(iso) {
      const m = /^(\d{4})-(\d{2})-(\d{2})$/.exec(String(iso || '').trim());
      if (!m) return new Date(Date.UTC(2026, 11, 24));
      return new Date(Date.UTC(Number(m[1]), Number(m[2]) - 1, Number(m[3])));
    }

    function dateUtcToIso(dt) {
      return `${dt.getUTCFullYear()}-${pad2(dt.getUTCMonth() + 1)}-${pad2(dt.getUTCDate())}`;
    }

    function addDaysIso(iso, days) {
      const dt = parseIsoUtc(iso);
      dt.setUTCDate(dt.getUTCDate() + Number(days || 0));
      return dateUtcToIso(dt);
    }

    function getMondayIso(iso) {
      const dt = parseIsoUtc(iso);
      const dow = dt.getUTCDay();
      const diff = dow === 0 ? -6 : 1 - dow;
      dt.setUTCDate(dt.getUTCDate() + diff);
      return dateUtcToIso(dt);
    }

    function getMonthIsos(monthIso) {
      const m = /^(\d{4})-(\d{2})$/.exec(String(monthIso || '').trim());
      const y = m ? Number(m[1]) : 2026;
      const mo = m ? Number(m[2]) : 12;
      const days = new Date(Date.UTC(y, mo, 0)).getUTCDate();
      const out = [];
      for (let d = 1; d <= days; d++) out.push(`${y}-${pad2(mo)}-${pad2(d)}`);
      return out;
    }

    function getMonthWeeks(monthIso) {
      const isos = getMonthIsos(monthIso);
      const weeks = [];
      let cur = [];
      isos.forEach((iso, idx) => {
        const dow = parseIsoUtc(iso).getUTCDay();
        if (idx > 0 && dow === 1 && cur.length > 0) {
          weeks.push(cur);
          cur = [];
        }
        cur.push(iso);
      });
      if (cur.length > 0) weeks.push(cur);
      return weeks.map((dates, i) => ({
        weekNum: i + 1,
        label: `Week ${i + 1}`,
        startIso: dates[0],
        endIso: dates[dates.length - 1],
        dates
      }));
    }

    function getYearIsos(year) {
      const y = Number(year) || 2026;
      const out = [];
      const dt = new Date(Date.UTC(y, 0, 1));
      while (dt.getUTCFullYear() === y) {
        out.push(dateUtcToIso(dt));
        dt.setUTCDate(dt.getUTCDate() + 1);
      }
      return out;
    }

    function getDatesInRange(startIso, endIso) {
      if (!startIso || !endIso || startIso > endIso) return [];
      const out = [];
      let cur = startIso;
      let guard = 0;
      while (cur <= endIso && guard < 400) {
        out.push(cur);
        cur = addDaysIso(cur, 1);
        guard++;
      }
      return out;
    }

    function formatMonthLabel(monthIso) {
      const m = /^(\d{4})-(\d{2})$/.exec(String(monthIso || '').trim());
      if (!m) return String(monthIso || '');
      return `${MONTH_NAMES[Number(m[2]) - 1] || 'Month'} ${m[1]}`;
    }

    function formatIsoToDmy(iso) {
      const m = /^(\d{4})-(\d{2})-(\d{2})$/.exec(String(iso || '').trim());
      if (!m) return String(iso || '');
      return `${m[3]}/${m[2]}/${m[1]}`;
    }

    function formatIsoToShortDmy(iso) {
      const m = /^(\d{4})-(\d{2})-(\d{2})$/.exec(String(iso || '').trim());
      if (!m) return String(iso || '');
      return `${m[3]}/${m[2]}`;
    }

    function formatIsoToPortalDate(iso) {
      const m = /^(\d{4})-(\d{2})-(\d{2})$/.exec(String(iso || '').trim());
      if (!m) return String(iso || '');
      return `${m[3]}-${MONTH_SHORT[Number(m[2]) - 1] || 'Jan'}-${m[1]}`;
    }

    /* =========================================================================
       3. EMAIL, AGENT & LEGACY RECOVERY HELPERS
       ========================================================================= */
    function normalizeEmail(raw) {
      return String(raw || '').trim().toLowerCase();
    }

    function isValidEmail(raw) {
      const e = normalizeEmail(raw);
      return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(e);
    }

    function canonicalNameForMatch(name) {
      return String(name || '')
        .toLowerCase()
        .replace(/[^a-z\s]/g, ' ')
        .replace(/\s+/g, ' ')
        .trim();
    }

    // Allows safe domain-matched typo tolerance such as parmita <-> paramita
    function emailsMatchLoosely(a, b) {
      const ea = normalizeEmail(a);
      const eb = normalizeEmail(b);
      if (!ea || !eb) return false;
      if (ea === eb) return true;
      const [la, da] = ea.split('@');
      const [lb, db] = eb.split('@');
      if (!da || !db || da !== db) return false;
      const norm = (x) => x.replace(/paramita/g, 'parmita').replace(/[._-]/g, '');
      return norm(la) === norm(lb);
    }

    function getAgentKey(agent) {
      return String((agent && (agent.empId || agent.id)) || '').trim().toUpperCase();
    }

    function buildDefaultAgents() {
      return [
        { empId: 'RZP6291', empName: 'Abhishek Sharma R', email: 'abhishek.sharma@razorpay.com', isAdmin: true, inRoster: false },
        { empId: 'RZP8163', empName: 'Neelam Kumari', email: 'neelam.kumari@razorpay.com', isAdmin: false, inRoster: true },
        { empId: 'RZP8221', empName: 'Shivani J', email: 'shivani.j@razorpay.com', isAdmin: false, inRoster: true },
        { empId: 'RZP8217', empName: 'Goutom Das', email: 'goutom.das@razorpay.com', isAdmin: true, inRoster: true },
        { empId: 'RZP8730', empName: 'Parmita Kar', email: 'parmita.kar@razorpay.com', isAdmin: false, inRoster: true },
        { empId: 'RZP8790', empName: 'Biswamohan Pati', email: 'biswamohan.pati@razorpay.com', isAdmin: false, inRoster: true },
        { empId: 'RZP8787', empName: 'Anushka Singh', email: 'anushka.singh@razorpay.com', isAdmin: false, inRoster: true },
        { empId: 'RZP8800', empName: 'Adityaraj Naik', email: 'adityaraj.naik@razorpay.com', isAdmin: false, inRoster: true }
      ];
    }

    // Safely migrates older localStorage records, strips removed agents, recovers missing emails, and ensures Admins never disappear
    function normalizeLoadedAgents(rawList) {
      const defaults = buildDefaultAgents();
      if (!Array.isArray(rawList) || rawList.length === 0) return defaults;

      const seen = new Set();
      const cleaned = [];

      rawList.forEach((item) => {
        if (!item || typeof item !== 'object') return;
        const rawId = String(item.empId || item.id || '').trim().toUpperCase();
        const rawName = String(item.empName || item.name || '').trim();
        if (!rawId && !rawName) return;
        const compactId = rawId.replace(/[^A-Z0-9]/g, '');
        const canonName = canonicalNameForMatch(rawName);
        if (REMOVED_EMP_IDS.has(rawId) || REMOVED_EMP_IDS.has(compactId) || REMOVED_EMP_NAMES.has(canonName)) return;

        const def = (compactId ? defaults.find((d) => d.empId.replace(/[^A-Z0-9]/g, '') === compactId) : null)
          || defaults.find((d) => canonicalNameForMatch(d.empName) === canonName)
          || (canonName.split(' ')[0] === 'parmita' ? defaults.find((d) => d.empId === 'RZP8730') : null);

        const empId = rawId || (def ? def.empId : '');
        if (!empId || REMOVED_EMP_IDS.has(empId) || seen.has(empId)) return;
        seen.add(empId);

        const empName = rawName || (def ? def.empName : empId);
        const rawEmail = normalizeEmail(item.email || item.workEmail || item.mail || '');
        const email = isValidEmail(rawEmail) ? rawEmail : (def ? def.email : '');

        const roleStr = String(item.role || '').toLowerCase();
        const hasAdminFlag = item.isAdmin === true || item.admin === true || roleStr.includes('admin');
        const isDefaultAdmin = Boolean(def && def.isAdmin);
        const isAdmin = hasAdminFlag || (item.isAdmin === undefined && item.admin === undefined && isDefaultAdmin);

        let inRoster = item.inRoster !== undefined ? Boolean(item.inRoster) : (def ? def.inRoster : true);
        if (roleStr.includes('off-roster') || roleStr.includes('off roster')) inRoster = false;
        if (empId === 'RZP6291' && item.inRoster === undefined) inRoster = false;

        cleaned.push({ empId, empName, email, isAdmin, inRoster });
      });

      if (!cleaned.length) return defaults;

      // Guarantee at least the default Admin accounts exist so Admin Unlock dropdown is never empty
      if (!cleaned.some((a) => a.isAdmin)) {
        ['RZP6291', 'RZP8217'].forEach((adminId) => {
          const idx = cleaned.findIndex((a) => a.empId === adminId);
          if (idx >= 0) {
            cleaned[idx] = { ...cleaned[idx], isAdmin: true };
          } else {
            const defAdmin = defaults.find((d) => d.empId === adminId);
            if (defAdmin) cleaned.unshift({ ...defAdmin });
          }
        });
      }
      return cleaned;
    }

    /* =========================================================================
       4. SHIFT METADATA, STATS, HC SPLIT RULES & DRAFT ENGINE
       ========================================================================= */
    function getShiftMeta(code) {
      const up = String(code || '').trim().toUpperCase();
      return SHIFT_META[up] || null;
    }

    function normalizeShiftCode(raw) {
      const s = String(raw || '').trim().toUpperCase();
      if (!s || s === '-' || s === '—' || s === '–' || s === 'N/A' || s === 'NA' || s === 'NONE') return '';
      if (s === 'M' || s === 'MAKER' || s === 'MAKER (M)' || s === 'WORK' || s === 'WORKING' || s === 'W') return 'M';
      if (s === 'P' || s === 'PRESENT' || s === 'PR' || s === 'PRESENT (MAKER)' || s === 'PRESENT (MAKER) (P)') return 'P';
      if (s === 'C' || s === 'CHECK' || s === 'CHECKER' || s === 'CHECKER (C)' || s === 'CHK') return 'C';
      if (s === 'WO' || s === 'W/O' || s === 'WEEKOFF' || s === 'WEEK OFF' || s === 'OFF' || s === 'WEEK-OFF' || s === 'W.O') return 'WO';
      if (s === 'SL' || s === 'SICK' || s === 'SICK LEAVE' || s === 'SICK LEAVE (SL)') return 'SL';
      if (s === 'PL' || s === 'PRIVILEGE' || s === 'PRIVILEGE LEAVE' || s === 'PRIVILEGE LEAVE (PL)' || s === 'EL' || s === 'CL' || s === 'LEAVE' || s === 'L') return 'PL';
      if (s === 'TR' || s === 'TRAIN' || s === 'TRAINING' || s === 'KT' || s === 'INDUCTION' || s === 'CERTIFICATION') return 'TR';
      if (s === 'HD' || s === 'HALF' || s === 'HALF DAY' || s === 'HALFDAY') return 'HD';
      if (s === 'MH' || s === 'MANDATORY HOLIDAY' || s === 'HOLIDAY' || s === 'PUBLIC HOLIDAY' || s === 'H') return 'MH';
      if (s === 'OH' || s === 'OPTIONAL HOLIDAY' || s === 'OPT HOL' || s === 'OPT. HOL' || s === 'RH') return 'OH';
      if (/\bCHECKER\b/.test(s)) return 'C';
      if (/\bMAKER\b/.test(s)) return 'M';
      if (/\bWEEK\s*OFF\b/.test(s)) return 'WO';
      if (/\bSICK\b/.test(s)) return 'SL';
      if (/\bPRIVILEGE\b/.test(s)) return 'PL';
      if (/\bTRAINING\b/.test(s)) return 'TR';
      if (/\bHALF\s*DAY\b/.test(s)) return 'HD';
      if (/\bOPTIONAL\b/.test(s)) return 'OH';
      if (/\bHOLIDAY\b/.test(s)) return 'MH';
      return '';
    }

    function sanitizeHcSplitRules(raw, maxHc = 8) {
      const cap = Math.max(8, Math.round(Number(maxHc) || 8));
      const out = {};
      for (let hc = 1; hc <= cap; hc++) {
        const src = raw && raw[hc];
        const def = DEFAULT_HC_SPLIT_RULES[hc] || { hc, makers: Math.max(0, hc - 2), checkers: Math.min(hc, 2) };
        let c = src && src.checkers !== undefined ? Math.round(Number(src.checkers)) : def.checkers;
        if (!Number.isFinite(c) || c < 0) c = def.checkers;
        c = Math.min(hc, c);
        out[hc] = { hc, makers: hc - c, checkers: c };
      }
      return out;
    }

    function formatHcSplitSummary(hcSplitMode, hcSplitRules, fixedMinCheckers) {
      if (hcSplitMode === 'FIXED') {
        const c = Math.max(0, Math.round(Number(fixedMinCheckers) || 0));
        return `Fixed ${c} Checker${c === 1 ? '' : 's'} / day`;
      }
      const r = sanitizeHcSplitRules(hcSplitRules, 8);
      const b5 = r[4].checkers;
      const allSame = [1, 2, 3, 4].every((h) => r[h].checkers === b5);
      if (allSame) {
        return `HC 6→${r[6].makers}M/${r[6].checkers}C · HC 5→${r[5].makers}M/${r[5].checkers}C · ≤4 HC→${b5}C`;
      }
      return `HC 6→${r[6].makers}M/${r[6].checkers}C · HC 5→${r[5].makers}M/${r[5].checkers}C · HC 4→${r[4].makers}M/${r[4].checkers}C`;
    }

    function resolveMakerCheckerSplit(dayHc, mode, rules, fixedMinCheckers) {
      const hc = Math.max(0, Math.floor(Number(dayHc) || 0));
      if (hc === 0) return { hc: 0, makers: 0, checkers: 0 };
      if (mode === 'FIXED') {
        const c = Math.max(0, Math.min(hc, Math.round(Number(fixedMinCheckers) || 0)));
        return { hc, makers: hc - c, checkers: c };
      }
      const safeRules = sanitizeHcSplitRules(rules, Math.max(8, hc));
      const matched = safeRules[hc];
      if (matched) return { hc, makers: matched.makers, checkers: matched.checkers };
      const c = Math.min(hc, 2);
      return { hc, makers: hc - c, checkers: c };
    }

    // Check whether a Mon=0..Sun=6 day index matches the selected Auto-Capture scope
    function isAutoCaptureTargetDay(dIdx, scope) {
      if (scope === 'ALL') return true;
      if (scope === 'WEEKDAY') return dIdx >= 0 && dIdx <= 4;
      return dIdx === 5 || dIdx === 6; // Default: Sat & Sun
    }

    function getAutoCaptureScopeLabel(scope) {
      if (scope === 'ALL') return 'All Days';
      if (scope === 'WEEKDAY') return 'Weekdays (Mon–Fri)';
      return 'Sat & Sun';
    }

    // Enforce exact 4–3 HC -> 3–2 Maker + 1 Checker split when Auto-Capture is active
    function resolveAutoCaptureSplit(dayHc) {
      const hc = Math.max(0, Math.floor(Number(dayHc) || 0));
      if (hc === 0) return { hc: 0, makers: 0, checkers: 0 };
      if (hc === 4) return { hc: 4, makers: 3, checkers: 1 };
      if (hc === 3) return { hc: 3, makers: 2, checkers: 1 };
      if (hc === 2) return { hc: 2, makers: 1, checkers: 1 };
      if (hc === 1) return { hc: 1, makers: 0, checkers: 1 };
      return { hc, makers: hc - 1, checkers: 1 };
    }

    function normalizeDayPair(pair) {
      const a = Number(pair[0]);
      const b = Number(pair[1]);
      return a <= b ? [a, b] : [b, a];
    }

    function buildAllWeekDayPairs(consecutiveOnly) {
      if (consecutiveOnly) {
        return [[0, 1], [1, 2], [2, 3], [3, 4], [4, 5], [5, 6], [0, 6]];
      }
      const pairs = [];
      for (let a = 0; a < 7; a++) {
        for (let b = a + 1; b < 7; b++) pairs.push([a, b]);
      }
      return pairs;
    }

    function buildRosterDraftVariant(opts) {
      const {
        id, label, strategyName, description, rosterAgents, startIso, endIso,
        scopeKey, scopeLabel, minCheckers, minHc, hcSplitMode, hcSplitRules,
        woPattern, wkndAutoCapture, wkndMinHc, wkndMaxHc, autoCaptureScope,
        holidaysMap, holidayMode, holidayMinHc, variantIdx, seed
      } = opts;

      const agentsClean = Array.isArray(rosterAgents) ? rosterAgents.filter((a) => a && a.inRoster !== false) : [];
      const n = agentsClean.length;
      if (n === 0 || !startIso || !endIso) return null;

      const orderedAgents = variantIdx === 3 ? agentsClean.slice().reverse() : agentsClean.slice();
      const orderedKeys = orderedAgents.map((a) => getAgentKey(a));
      const draftCells = {};
      const checkerCounts = {};
      orderedKeys.forEach((k) => { draftCells[k] = {}; checkerCounts[k] = 0; });

      const safeMinHc = Math.max(1, Math.min(n, Number(minHc) || 5));
      const safeMinCheckers = Math.max(0, Math.min(n, Number(minCheckers) || 1));
      const safeMode = hcSplitMode === 'FIXED' ? 'FIXED' : 'HC_RULE';
      const safeRules = sanitizeHcSplitRules(hcSplitRules, Math.max(8, n));

      const useAutoCapture = wkndAutoCapture !== undefined ? Boolean(wkndAutoCapture) : true;
      const capScope = autoCaptureScope || 'WEEKEND';
      const safeCapMinHc = Math.max(1, Math.min(n, Number(wkndMinHc) || 3));
      const safeCapMaxHc = Math.max(safeCapMinHc, Math.min(n, Number(wkndMaxHc) || 4));

      const safeHolMode = holidayMode || 'IGNORE';
      const safeHolMinHc = Math.max(0, Math.min(n, Number(holidayMinHc) || 3));
      const holLookup = (holidaysMap && typeof holidaysMap === 'object') ? holidaysMap : {};

      const consecutiveOnly = woPattern === 'CONSECUTIVE';
      const allPairs = buildAllWeekDayPairs(consecutiveOnly);

      const getDayBounds = (dIdx) => {
        if (useAutoCapture && isAutoCaptureTargetDay(dIdx, capScope)) {
          return { minOff: Math.max(0, n - safeCapMaxHc), maxOff: Math.max(0, n - safeCapMinHc) };
        }
        return { minOff: 0, maxOff: Math.max(0, n - safeMinHc) };
      };

      const weekdayPool = consecutiveOnly
        ? [[0, 1], [1, 2], [2, 3], [3, 4], [4, 5], [5, 6], [0, 6]]
        : [[0, 1], [1, 2], [2, 3], [3, 4], [0, 2], [1, 3], [2, 4], [0, 3], [1, 4], [0, 4]];
      const weekendPool = [[5, 6], [4, 5], [0, 6], [3, 4], [2, 3], [1, 2], [0, 1]];

      let wkStart = getMondayIso(startIso);
      let w = 0;
      const sd = Number(seed) || 0;

      // Support multi-month and full-year ranges without stopping early at 12 weeks
      while (wkStart <= endIso && w < 60) {
        const wkIsos = Array.from({ length: 7 }, (_, d) => addDaysIso(wkStart, d));
        const offCountDay = [0, 0, 0, 0, 0, 0, 0];
        const woMap = {};

        orderedKeys.forEach((key, idx) => {
          woMap[key] = new Set();
          let candidatePairs = [];
          if (variantIdx === 1) {
            const rot = (idx * 2 + w + sd) % weekdayPool.length;
            candidatePairs = weekdayPool.slice(rot).concat(weekdayPool.slice(0, rot));
          } else if (variantIdx === 2) {
            const rot = (idx + w + sd) % weekendPool.length;
            candidatePairs = weekendPool.slice(rot).concat(weekendPool.slice(0, rot));
          } else if (variantIdx === 3) {
            const p = (idx * 3 + w + sd + 2) % 7;
            candidatePairs = [normalizeDayPair([p, (p + 1) % 7]), normalizeDayPair([p, (p + 2) % 7])].concat(weekendPool);
          } else {
            const p = (idx * 2 + w + sd) % 7;
            candidatePairs = [normalizeDayPair([p, (p + 1) % 7])].concat(weekdayPool);
          }

          let chosen = null;

          // Priority 1: Fill auto-captured target days (e.g. Sat/Sun) into [3..4 HC] window first
          if (useAutoCapture) {
            let bestCapScore = Infinity;
            allPairs.forEach((pr) => {
              const a = pr[0];
              const b = pr[1];
              const bA = getDayBounds(a);
              const bB = getDayBounds(b);
              if (offCountDay[a] >= bA.maxOff || offCountDay[b] >= bB.maxOff) return;
              const needA = isAutoCaptureTargetDay(a, capScope) && offCountDay[a] < bA.minOff ? 1 : 0;
              const needB = isAutoCaptureTargetDay(b, capScope) && offCountDay[b] < bB.minOff ? 1 : 0;
              if (needA + needB === 0) return;
              const score = -(needA + needB) * 500 + (offCountDay[a] + offCountDay[b]) * 50 + ((a + b + idx + w + sd) % 7);
              if (score < bestCapScore) { bestCapScore = score; chosen = pr; }
            });
          }

          // Priority 2: Standard rotation within daily maxOff bounds
          if (!chosen) {
            for (let c = 0; c < candidatePairs.length; c++) {
              const pair = normalizeDayPair(candidatePairs[c]);
              if (consecutiveOnly && !((pair[1] - pair[0] === 1) || (pair[0] === 0 && pair[1] === 6))) continue;
              const b0 = getDayBounds(pair[0]);
              const b1 = getDayBounds(pair[1]);
              if (offCountDay[pair[0]] < b0.maxOff && offCountDay[pair[1]] < b1.maxOff) {
                chosen = pair;
                break;
              }
            }
          }

          // Priority 3: Smart even-spread fallback respecting target-day caps as closely as possible
          if (!chosen) {
            const prefIndex = {};
            candidatePairs.forEach((pr, rk) => {
              const np = normalizeDayPair(pr);
              const pk = `${np[0]}-${np[1]}`;
              if (prefIndex[pk] === undefined) prefIndex[pk] = rk;
            });
            let bestScore = Infinity;
            allPairs.forEach((pr) => {
              const a = pr[0];
              const b = pr[1];
              const bA = getDayBounds(a);
              const bB = getDayBounds(b);
              const overA = Math.max(0, (offCountDay[a] + 1) - bA.maxOff);
              const overB = Math.max(0, (offCountDay[b] + 1) - bB.maxOff);
              const peak = Math.max(offCountDay[a], offCountDay[b]);
              const sum = offCountDay[a] + offCountDay[b];
              const pref = prefIndex[`${a}-${b}`] !== undefined ? prefIndex[`${a}-${b}`] : 20;
              const wkndPen = (variantIdx === 1 && (a === 5 || a === 6 || b === 5 || b === 6)) ? 6 : 0;
              const score = (overA + overB) * 5000 + peak * 1000 + sum * 100 + pref + wkndPen;
              if (score < bestScore) { bestScore = score; chosen = pr; }
            });
          }

          if (chosen) {
            woMap[key].add(chosen[0]);
            woMap[key].add(chosen[1]);
            offCountDay[chosen[0]]++;
            offCountDay[chosen[1]]++;
          }
        });

        wkIsos.forEach((iso, dIdx) => {
          if (iso < startIso || iso > endIso) return;
          const hol = holLookup[iso];
          const workingKeys = orderedKeys.filter((k) => !woMap[k].has(dIdx));

          // Holiday handling inside Auto-Plan (MH / OH)
          if (hol && safeHolMode === 'ALL_HOLIDAY') {
            orderedKeys.forEach((key) => { draftCells[key][iso] = hol.type === 'OH' ? 'OH' : 'MH'; });
            return;
          }
          if (hol && safeHolMode === 'STAFF_MIN') {
            const staffCount = Math.min(orderedKeys.length, Math.max(0, safeHolMinHc));
            const pool = workingKeys.length >= staffCount ? workingKeys : orderedKeys;
            const rotatedPool = pool.slice().sort((ka, kb) => {
              const ia = orderedKeys.indexOf(ka);
              const ib = orderedKeys.indexOf(kb);
              return ((ia + w + dIdx + sd) % n) - ((ib + w + dIdx + sd) % n);
            });
            const staffKeys = rotatedPool.slice(0, staffCount);
            const staffSet = new Set(staffKeys);
            const holSplit = resolveAutoCaptureSplit(staffCount);
            const holCheckers = new Set(
              staffKeys.slice().sort((ka, kb) => (checkerCounts[ka] || 0) - (checkerCounts[kb] || 0)).slice(0, holSplit.checkers)
            );
            orderedKeys.forEach((key) => {
              if (staffSet.has(key)) {
                const role = holCheckers.has(key) ? 'C' : 'M';
                draftCells[key][iso] = role;
                if (role === 'C') checkerCounts[key] = (checkerCounts[key] || 0) + 1;
              } else {
                draftCells[key][iso] = hol.type === 'OH' ? 'OH' : 'MH';
              }
            });
            return;
          }

          // Standard Maker / Checker split (uses Auto-Capture 4–3 HC -> 3–2M / 1C on target days)
          const split = (useAutoCapture && isAutoCaptureTargetDay(dIdx, capScope) && workingKeys.length <= 4)
            ? resolveAutoCaptureSplit(workingKeys.length)
            : resolveMakerCheckerSplit(workingKeys.length, safeMode, safeRules, safeMinCheckers);

          const sortedWork = workingKeys.slice().sort((ka, kb) => {
            const diff = (checkerCounts[ka] || 0) - (checkerCounts[kb] || 0);
            if (diff !== 0) return diff;
            return ((orderedKeys.indexOf(ka) + w + dIdx + sd) % n) - ((orderedKeys.indexOf(kb) + w + dIdx + sd) % n);
          });
          const checkerSet = new Set(sortedWork.slice(0, split.checkers));

          orderedKeys.forEach((key) => {
            if (woMap[key].has(dIdx)) {
              draftCells[key][iso] = 'WO';
            } else if (checkerSet.has(key)) {
              draftCells[key][iso] = 'C';
              checkerCounts[key] = (checkerCounts[key] || 0) + 1;
            } else {
              draftCells[key][iso] = 'M';
            }
          });
        });

        wkStart = addDaysIso(wkStart, 7);
        w++;
      }

      return {
        id,
        label,
        variantIdx,
        strategyName,
        description,
        scopeKey,
        scopeLabel,
        startIso,
        endIso,
        cells: draftCells,
        createdAt: getIstDateParts(new Date()).dmy
      };
    }

    function generateBalancedScheduleForRange(rosterAgents, startIso, endIso, seed = 0) {
      const built = buildRosterDraftVariant({
        id: 'TMP',
        label: 'Draft',
        strategyName: 'Balanced',
        description: '',
        rosterAgents,
        startIso,
        endIso,
        scopeKey: 'TMP',
        scopeLabel: 'TMP',
        minCheckers: 1,
        minHc: Math.min(5, rosterAgents.length || 5),
        hcSplitMode: 'HC_RULE',
        hcSplitRules: DEFAULT_HC_SPLIT_RULES,
        woPattern: 'CONSECUTIVE',
        wkndAutoCapture: true,
        wkndMinHc: 3,
        wkndMaxHc: 4,
        autoCaptureScope: 'WEEKEND',
        holidaysMap: {},
        holidayMode: 'IGNORE',
        holidayMinHc: 3,
        variantIdx: 0,
        seed
      });
      return built ? built.cells : {};
    }

    function calcDayStats(cells, rosterAgents, iso) {
      const st = { hc: 0, maker: 0, checker: 0, wo: 0, sl: 0, pl: 0, hd: 0, mh: 0, oh: 0, tr: 0, mcTotal: 0 };
      if (!rosterAgents || !rosterAgents.length) return st;
      rosterAgents.forEach((ag) => {
        const k = getAgentKey(ag);
        const code = String((cells && cells[k] && cells[k][iso]) || '').toUpperCase();
        if (code === 'M' || code === 'P') { st.maker++; st.hc++; }
        else if (code === 'C') { st.checker++; st.hc++; }
        else if (code === 'TR') { st.tr++; st.hc++; }
        else if (code === 'HD') { st.hd++; st.hc++; }
        else if (code === 'WO') st.wo++;
        else if (code === 'SL') st.sl++;
        else if (code === 'PL') st.pl++;
        else if (code === 'MH') st.mh++;
        else if (code === 'OH') st.oh++;
      });
      st.mcTotal = st.maker + st.checker;
      return st;
    }

    function calcAgentStatsForDates(cells, agentKey, isos) {
      const st = { hc: 0, maker: 0, checker: 0, mcTotal: 0, wo: 0, satWo: 0, sunWo: 0, weekendWo: 0, sl: 0, pl: 0, hd: 0, mh: 0, oh: 0, tr: 0 };
      const map = (cells && cells[agentKey]) || {};
      (isos || []).forEach((iso) => {
        const code = String(map[iso] || '').toUpperCase();
        if (code === 'M' || code === 'P') { st.maker++; st.hc++; }
        else if (code === 'C') { st.checker++; st.hc++; }
        else if (code === 'TR') { st.tr++; st.hc++; }
        else if (code === 'HD') { st.hd++; st.hc++; }
        else if (code === 'WO') {
          st.wo++;
          const dow = parseIsoUtc(iso).getUTCDay();
          if (dow === 6) { st.satWo++; st.weekendWo++; }
          else if (dow === 0) { st.sunWo++; st.weekendWo++; }
        }
        else if (code === 'SL') st.sl++;
        else if (code === 'PL') st.pl++;
        else if (code === 'MH') st.mh++;
        else if (code === 'OH') st.oh++;
      });
      st.mcTotal = st.maker + st.checker;
      return st;
    }

    function buildAgentDateBuckets(cells, agentKey, isos) {
      const b = { maker: [], checker: [], mc: [], pl: [], sl: [], wo: [], weekendWo: [], tr: [], hd: [], mh: [], oh: [] };
      const map = (cells && cells[agentKey]) || {};
      (isos || []).forEach((iso) => {
        const code = String(map[iso] || '').toUpperCase();
        if (!code) return;
        const dt = parseIsoUtc(iso);
        const dow = dt.getUTCDay();
        const entry = { iso, dmy: formatIsoToDmy(iso), dayShort: DAY_SHORT[dow], code };
        if (code === 'M' || code === 'P') { b.maker.push(entry); b.mc.push(entry); }
        else if (code === 'C') { b.checker.push(entry); b.mc.push(entry); }
        else if (code === 'PL') b.pl.push(entry);
        else if (code === 'SL') b.sl.push(entry);
        else if (code === 'WO') {
          b.wo.push(entry);
          if (dow === 0 || dow === 6) b.weekendWo.push(entry);
        }
        else if (code === 'TR') b.tr.push(entry);
        else if (code === 'HD') b.hd.push(entry);
        else if (code === 'MH') b.mh.push(entry);
        else if (code === 'OH') b.oh.push(entry);
      });
      return b;
    }

    function sumStatsList(list) {
      const tot = { hc: 0, maker: 0, checker: 0, mcTotal: 0, wo: 0, satWo: 0, sunWo: 0, weekendWo: 0, sl: 0, pl: 0, hd: 0, mh: 0, oh: 0, tr: 0 };
      (list || []).forEach((s) => {
        if (!s) return;
        tot.hc += s.hc || 0;
        tot.maker += s.maker || 0;
        tot.checker += s.checker || 0;
        tot.mcTotal += s.mcTotal || ((s.maker || 0) + (s.checker || 0));
        tot.wo += s.wo || 0;
        tot.satWo += s.satWo || 0;
        tot.sunWo += s.sunWo || 0;
        tot.weekendWo += s.weekendWo || 0;
        tot.sl += s.sl || 0;
        tot.pl += s.pl || 0;
        tot.hd += s.hd || 0;
        tot.mh += s.mh || 0;
        tot.oh += s.oh || 0;
        tot.tr += s.tr || 0;
      });
      return tot;
    }

    function computeDraftAnalytics(draft, rosterAgents, minHc) {
      if (!draft || !draft.cells || !draft.startIso || !draft.endIso) {
        return { totalCells: 0, minDayHc: 0, maxDayHc: 0, avgDayHc: 0, lowHcDays: 0, dayRows: [], agentRows: [] };
      }
      const isos = getDatesInRange(draft.startIso, draft.endIso);
      const dayRows = isos.map((iso) => ({ iso, dt: parseIsoUtc(iso), stats: calcDayStats(draft.cells, rosterAgents, iso) }));
      const hcValues = dayRows.map((d) => d.stats.hc);
      const minDayHc = hcValues.length ? Math.min(...hcValues) : 0;
      const maxDayHc = hcValues.length ? Math.max(...hcValues) : 0;
      const sumHc = hcValues.reduce((a, b) => a + b, 0);
      const avgDayHc = hcValues.length ? (sumHc / hcValues.length).toFixed(1) : '0.0';
      const lowHcDays = dayRows.filter((d) => d.stats.hc > 0 && d.stats.hc < minHc).length;
      const agentRows = rosterAgents.map((ag) => {
        const key = getAgentKey(ag);
        const st = calcAgentStatsForDates(draft.cells, key, isos);
        return { agent: ag, key, stats: st };
      });
      return {
        totalCells: isos.length * rosterAgents.length,
        minDayHc,
        maxDayHc,
        avgDayHc,
        lowHcDays,
        dayRows,
        agentRows
      };
    }

    function buildDefaultCells(agentsList) {
      if (typeof window !== 'undefined' && window.__VCIP_SNAPSHOT__ && window.__VCIP_SNAPSHOT__.cells && Object.keys(window.__VCIP_SNAPSHOT__.cells).length > 0) {
        return JSON.parse(JSON.stringify(window.__VCIP_SNAPSHOT__.cells));
      }
      const rosterOnly = (agentsList || []).filter((a) => a && a.inRoster !== false);
      const holMap = {};
      BUILTIN_KARNATAKA_HOLIDAYS.forEach((h) => { holMap[h.iso] = h; });
      const built = buildRosterDraftVariant({
        id: 'DEFAULT',
        label: 'Default',
        strategyName: 'Balanced',
        description: '',
        rosterAgents: rosterOnly,
        startIso: '2026-10-01',
        endIso: '2027-03-31',
        scopeKey: 'DEFAULT',
        scopeLabel: 'DEFAULT',
        minCheckers: 1,
        minHc: 5,
        hcSplitMode: 'HC_RULE',
        hcSplitRules: DEFAULT_HC_SPLIT_RULES,
        woPattern: 'CONSECUTIVE',
        wkndAutoCapture: true,
        wkndMinHc: 3,
        wkndMaxHc: 4,
        autoCaptureScope: 'WEEKEND',
        holidaysMap: holMap,
        holidayMode: 'IGNORE',
        holidayMinHc: 3,
        variantIdx: 0,
        seed: 2
      });
      const out = built ? built.cells : {};
      // Add sample realistic SL / PL entries so all colors are visible right away
      // (avoid overriding 24/12/2026 with a single agent so the full 7-agent roster displays)
      if (rosterOnly[1] && out[getAgentKey(rosterOnly[1])]) out[getAgentKey(rosterOnly[1])]['2026-12-17'] = 'SL';
      if (rosterOnly[2] && out[getAgentKey(rosterOnly[2])]) out[getAgentKey(rosterOnly[2])]['2026-12-10'] = 'PL';
      if (rosterOnly[3] && out[getAgentKey(rosterOnly[3])]) out[getAgentKey(rosterOnly[3])]['2026-12-22'] = 'SL';
      return out;
    }

    function topUpMissingSchedule(savedCells, agentsList) {
      const next = JSON.parse(JSON.stringify(savedCells || {}));
      const rosterOnly = (agentsList || []).filter((a) => a && a.inRoster !== false);
      const defaults = buildDefaultCells(rosterOnly);
      rosterOnly.forEach((a) => {
        const k = getAgentKey(a);
        if (!next[k]) next[k] = {};
        Object.entries(defaults[k] || {}).forEach(([iso, code]) => {
          if (!next[k][iso]) next[k][iso] = code;
        });
      });
      return next;
    }

    function buildDefaultRequests() {
      return [
        {
          id: 'REQ-1001',
          agentKey: 'RZP8163',
          agentName: 'Neelam Kumari',
          type: 'PL',
          fromIso: '2026-12-28',
          toIso: '2026-12-29',
          swapWithKey: '',
          swapWithName: '',
          reason: 'Family travel year-end',
          status: 'Pending',
          createdAt: '23/12/2026 14:20 IST'
        }
      ];
    }

    /* =========================================================================
       5. SMART GOOGLE SHEET PARSER & FLEXIBLE DATE PARSING
       ========================================================================= */
    function toGoogleSheetCsvUrl(rawUrl) {
      const u = String(rawUrl || '').trim();
      if (!u) return '';
      if (/output=csv|format=csv|tqx=out:csv/i.test(u)) return u;
      const mId = /\/spreadsheets\/d\/([a-zA-Z0-9_-]+)/.exec(u);
      if (mId) {
        const gidMatch = /[?#&]gid=(\d+)/.exec(u);
        const gid = gidMatch ? gidMatch[1] : '0';
        return `https://docs.google.com/spreadsheets/d/${mId[1]}/export?format=csv&gid=${gid}`;
      }
      return u;
    }

    // Strips weekday prefixes/suffixes, line breaks, and ordinal suffixes from header dates
    function cleanDateHeader(raw) {
      let s = String(raw || '').replace(/[\r\n]+/g, ' ').replace(/\s+/g, ' ').trim();
      if (!s) return '';
      s = s.replace(/[\(\[]\s*(?:mon|monday|tue|tues|tuesday|wed|wednesday|thu|thur|thurs|thursday|fri|friday|sat|saturday|sun|sunday)\s*[\)\]]/gi, ' ');
      s = s.replace(/^(?:mon|monday|tue|tues|tuesday|wed|wednesday|thu|thur|thurs|thursday|fri|friday|sat|saturday|sun|sunday)[\s,.\-:/]+/i, '');
      s = s.replace(/[\s,.\-:/]+(?:mon|monday|tue|tues|tuesday|wed|wednesday|thu|thur|thurs|thursday|fri|friday|sat|saturday|sun|sunday)$/i, '');
      s = s.replace(/\b(\d{1,2})(?:st|nd|rd|th)\b/gi, '$1');
      return s.replace(/\s+/g, ' ').trim();
    }

    // Detects DMY vs MDY consistently across the whole header row when AUTO is chosen
    function detectRowDateOrder(cells, pref = 'AUTO') {
      if (pref === 'DMY' || pref === 'MDY') return pref;
      let firstGt12 = 0;
      let secondGt12 = 0;
      (cells || []).forEach((cell) => {
        const s = cleanDateHeader(cell);
        const mNum = /^(\d{1,2})[\/.\-](\d{1,2})(?:[\/.\-](\d{2,4}))?$/.exec(s);
        if (!mNum) return;
        const a = Number(mNum[1]);
        const b = Number(mNum[2]);
        if (a > 12 && b <= 12) firstGt12++;
        else if (b > 12 && a <= 12) secondGt12++;
      });
      return secondGt12 > firstGt12 ? 'MDY' : 'DMY';
    }

    function parseFlexibleDateInfo(raw, dateOrderPref = 'AUTO', fallbackYear = 2026) {
      const s = cleanDateHeader(raw);
      if (!s) return null;

      const monMap = {
        jan: 1, january: 1,
        feb: 2, february: 2,
        mar: 3, march: 3,
        apr: 4, april: 4,
        may: 5,
        jun: 6, june: 6,
        jul: 7, july: 7,
        aug: 8, august: 8,
        sep: 9, sept: 9, september: 9,
        oct: 10, october: 10,
        nov: 11, november: 11,
        dec: 12, december: 12
      };

      const buildValid = (y, mo, d, hasYear) => {
        const yr = y < 100 ? 2000 + y : y;
        if (!Number.isFinite(yr) || yr < 2020 || yr > 2035) return null;
        if (!Number.isFinite(mo) || mo < 1 || mo > 12) return null;
        if (!Number.isFinite(d) || d < 1 || d > 31) return null;
        const maxD = new Date(Date.UTC(yr, mo, 0)).getUTCDate();
        if (d > maxD) return null;
        return { iso: `${yr}-${pad2(mo)}-${pad2(d)}`, year: yr, month: mo, day: d, hasYear };
      };

      // 1) ISO YYYY-MM-DD or YYYY/MM/DD
      const mIso = /^(\d{4})[\/.\-\s](\d{1,2})[\/.\-\s](\d{1,2})$/.exec(s);
      if (mIso) return buildValid(Number(mIso[1]), Number(mIso[2]), Number(mIso[3]), true);

      // 2) DD-MMM-YYYY or DD MMM (e.g., 24-Dec-2026, 24 Dec)
      const mText1 = /^(\d{1,2})[\s\/\-.,]+([A-Za-z]{3,9})(?:[\s\/\-.,]+(\d{2,4}))?$/.exec(s);
      if (mText1) {
        const mo = monMap[mText1[2].toLowerCase()];
        if (mo) return buildValid(mText1[3] ? Number(mText1[3]) : fallbackYear, mo, Number(mText1[1]), Boolean(mText1[3]));
      }

      // 3) MMM DD, YYYY or MMM-DD (e.g., Dec 24, 2026)
      const mText2 = /^([A-Za-z]{3,9})[\s\/\-.,]+(\d{1,2})(?:[\s\/\-.,]+(\d{2,4}))?$/.exec(s);
      if (mText2) {
        const mo = monMap[mText2[1].toLowerCase()];
        if (mo) return buildValid(mText2[3] ? Number(mText2[3]) : fallbackYear, mo, Number(mText2[2]), Boolean(mText2[3]));
      }

      // 4) Numeric DD/MM/YYYY, MM/DD/YYYY, DD.MM.YYYY, DD/MM
      const mNum = /^(\d{1,2})[\/.\-](\d{1,2})(?:[\/.\-](\d{2,4}))?$/.exec(s);
      if (mNum) {
        const a = Number(mNum[1]);
        const b = Number(mNum[2]);
        const hasYr = Boolean(mNum[3]);
        const yr = hasYr ? Number(mNum[3]) : fallbackYear;
        if (dateOrderPref === 'MDY') return buildValid(yr, a, b, hasYr);
        if (dateOrderPref === 'DMY') return buildValid(yr, b, a, hasYr);
        if (a > 12 && b <= 12) return buildValid(yr, b, a, hasYr);
        if (b > 12 && a <= 12) return buildValid(yr, a, b, hasYr);
        return buildValid(yr, b, a, hasYr);
      }

      return null;
    }

    function parseFlexibleDate(raw, dateOrderPref = 'AUTO', fallbackYear = 2026) {
      const info = parseFlexibleDateInfo(raw, dateOrderPref, fallbackYear);
      return info ? info.iso : null;
    }

    function detectDelimiter(rawText) {
      const sample = String(rawText || '').replace(/^\uFEFF/, '').split(/\r?\n/).filter((l) => l.trim().length > 0).slice(0, 8);
      let tab = 0; let comma = 0; let semi = 0;
      sample.forEach((ln) => {
        tab += (ln.match(/\t/g) || []).length;
        comma += (ln.match(/,/g) || []).length;
        semi += (ln.match(/;/g) || []).length;
      });
      if (tab >= comma && tab >= semi && tab > 0) return '\t';
      if (semi > comma && semi > 0) return ';';
      return ',';
    }

    // RFC-4180-safe grid parser: keeps leading empty tabs and handles quoted multiline headers
    function parseDelimitedGrid(rawText, delim) {
      const text = String(rawText || '').replace(/^\uFEFF/, '');
      const rows = [];
      let row = [];
      let field = '';
      let inQuotes = false;

      for (let i = 0; i < text.length; i++) {
        const ch = text[i];
        const next = text[i + 1];
        if (inQuotes) {
          if (ch === '"') {
            if (next === '"') { field += '"'; i++; }
            else inQuotes = false;
          } else {
            field += ch;
          }
        } else if (ch === '"' && field.length === 0) {
          inQuotes = true;
        } else if (ch === delim) {
          row.push(field.trim());
          field = '';
        } else if (ch === '\r') {
          row.push(field.trim());
          rows.push(row);
          row = [];
          field = '';
          if (next === '\n') i++;
        } else if (ch === '\n') {
          row.push(field.trim());
          rows.push(row);
          row = [];
          field = '';
        } else {
          field += ch;
        }
      }
      row.push(field.trim());
      rows.push(row);

      return rows.filter((r) => r.some((cell) => cell.length > 0));
    }

    function isMetadataHeaderLabel(cell) {
      const s = String(cell || '').replace(/[\r\n]+/g, ' ').trim();
      if (!s) return true;
      return /^(s\.?\s*no\.?|sr\.?\s*no\.?|#|emp(loyee)?\s*(id|code|no)?|id|emp(loyee)?\s*name|agent(\s*name)?|full\s*name|name|email(\s*id)?|work\s*email|mail|role|team|dept|department|location|manager|lead|shift|status|notes?|remarks?|total|count|hc|working|summary|maker|checker|wo|sl|pl|hd|mh|oh|tr|week\s*off)$/i.test(s);
    }

    function isBlankOrDashToken(raw) {
      const s = String(raw || '').trim();
      return !s || s === '-' || s === '—' || s === '–' || /^n\/?a$/i.test(s) || /^none$/i.test(s);
    }

    function parseSpreadsheetText(rawText, agentsList, dateOrderPref = 'AUTO', fallbackYear = 2026) {
      const result = {
        format: 'Matrix',
        matchedCells: 0,
        clearedCells: 0,
        updates: {},
        clears: {},
        emails: {},
        dates: [],
        matchedAgents: [],
        skippedOffRoster: [],
        unmatchedAgents: [],
        unrecognizedCodes: [],
        unparsedHeaders: [],
        duplicateDates: [],
        detectedDateOrder: dateOrderPref === 'MDY' ? 'MDY' : 'DMY',
        warnings: []
      };

      const rawStr = String(rawText || '').replace(/^\uFEFF/, '');
      const checkTrimmed = rawStr.trim();
      if (!checkTrimmed) return result;

      // Catch accidental Google Sheet URL pasted into the Paste box
      if (/^https?:\/\/\S+$/i.test(checkTrimmed)) {
        result.warnings.push('That looks like a URL, not spreadsheet cells. Paste it under the "Sheet Sync" tab instead.');
        return result;
      }

      const delim = detectDelimiter(rawStr);
      const grid = parseDelimitedGrid(rawStr, delim);
      if (grid.length < 2) {
        result.warnings.push('Need at least 2 rows (a header row plus data rows).');
        return result;
      }

      const rosterOnly = (agentsList || []).filter((a) => a && a.inRoster !== false);
      const offRoster = (agentsList || []).filter((a) => a && a.inRoster === false);

      const matchById = (arr, token) => {
        const up = String(token || '').trim().toUpperCase();
        if (!up) return null;
        const compact = up.replace(/[^A-Z0-9]/g, '');
        return arr.find((a) => getAgentKey(a) === up)
          || (compact ? arr.find((a) => getAgentKey(a).replace(/[^A-Z0-9]/g, '') === compact) : null)
          || null;
      };

      const matchByNameOrEmail = (arr, token) => {
        const t = String(token || '').trim();
        if (!t) return null;
        const canon = canonicalNameForMatch(t);
        return arr.find((a) => a.email && emailsMatchLoosely(a.email, t))
          || (canon ? arr.find((a) => canonicalNameForMatch(a.empName) === canon) : null)
          || (canon.length >= 4 ? arr.find((a) => canonicalNameForMatch(a.empName).startsWith(canon)) : null)
          || null;
      };

      const findAgent = (token) => {
        const idRoster = matchById(rosterOnly, token);
        if (idRoster) return { agent: idRoster, offRoster: false };
        const idOff = matchById(offRoster, token);
        if (idOff) return { agent: idOff, offRoster: true };
        const neRoster = matchByNameOrEmail(rosterOnly, token);
        if (neRoster) return { agent: neRoster, offRoster: false };
        const neOff = matchByNameOrEmail(offRoster, token);
        if (neOff) return { agent: neOff, offRoster: true };
        return null;
      };

      // Prioritize exact Emp ID across non-date columns before checking name/email
      const findAgentInRow = (row, colDates) => {
        const limit = Math.min(6, row.length);
        for (let c = 0; c < limit; c++) {
          if (colDates[c]) continue;
          const idR = matchById(rosterOnly, row[c]);
          if (idR) return { agent: idR, offRoster: false };
          const idO = matchById(offRoster, row[c]);
          if (idO) return { agent: idO, offRoster: true };
        }
        for (let c = 0; c < limit; c++) {
          if (colDates[c]) continue;
          const neR = matchByNameOrEmail(rosterOnly, row[c]);
          if (neR) return { agent: neR, offRoster: false };
          const neO = matchByNameOrEmail(offRoster, row[c]);
          if (neO) return { agent: neO, offRoster: true };
        }
        return null;
      };

      const matchedAgentSet = new Set();
      const skippedOffSet = new Set();
      const unmatchedSet = new Set();
      const unrecSet = new Set();
      const unparsedHeaderSet = new Set();
      const dupDateSet = new Set();
      const dateSet = new Set();

      // Choose the header row with the MOST valid dates (skips title rows like "Updated 24-Dec")
      let headerRowIdx = -1;
      let bestDateCount = 0;
      let bestOrder = dateOrderPref === 'MDY' ? 'MDY' : 'DMY';
      for (let r = 0; r < Math.min(10, grid.length); r++) {
        const rowOrder = detectRowDateOrder(grid[r], dateOrderPref);
        const dCount = grid[r].filter((cell) => Boolean(parseFlexibleDateInfo(cell, rowOrder, fallbackYear))).length;
        if (dCount > bestDateCount) {
          bestDateCount = dCount;
          headerRowIdx = r;
          bestOrder = rowOrder;
        }
      }

      if (headerRowIdx >= 0 && bestDateCount >= 1) {
        const headerRow = grid[headerRowIdx];
        result.detectedDateOrder = bestOrder;
        const colDates = {};
        const seenDates = {};
        let emailColIdx = -1;
        let curYear = fallbackYear;
        let prevMonth = null;

        headerRow.forEach((cell, c) => {
          const info = parseFlexibleDateInfo(cell, bestOrder, curYear);
          if (info) {
            let finalIso = info.iso;
            if (info.hasYear) {
              curYear = info.year;
              prevMonth = info.month;
            } else {
              if (prevMonth !== null && info.month < prevMonth) curYear += 1;
              prevMonth = info.month;
              finalIso = `${curYear}-${pad2(info.month)}-${pad2(info.day)}`;
            }
            colDates[c] = finalIso;
            if (seenDates[finalIso]) dupDateSet.add(finalIso);
            seenDates[finalIso] = true;
          } else if (/email|mail/i.test(cell)) {
            emailColIdx = c;
          } else if (cell && !isMetadataHeaderLabel(cell)) {
            unparsedHeaderSet.add(cell.replace(/[\r\n]+/g, ' '));
          }
        });

        const dateCols = Object.keys(colDates).map(Number).sort((a, b) => a - b);
        if (dateCols.length >= 1) {
          result.format = 'Matrix';
          for (let r = headerRowIdx + 1; r < grid.length; r++) {
            const row = grid[r];
            const found = findAgentInRow(row, colDates);
            if (!found) {
              const label = row.slice(0, 4).find((cell) => cell && !/^\d+$/.test(cell));
              if (label && !/total|count|hc|summary|working|maker|checker|week\s*off/i.test(label)) {
                unmatchedSet.add(label);
              }
              continue;
            }
            if (found.offRoster) { skippedOffSet.add(found.agent.empName); continue; }
            const k = getAgentKey(found.agent);
            matchedAgentSet.add(found.agent.empName);
            if (emailColIdx >= 0 && isValidEmail(row[emailColIdx])) {
              result.emails[k] = normalizeEmail(row[emailColIdx]);
            }
            dateCols.forEach((c) => {
              const iso = colDates[c];
              dateSet.add(iso);
              const rawCode = String(row[c] || '').trim();
              if (isBlankOrDashToken(rawCode)) {
                if (!result.clears[k]) result.clears[k] = [];
                result.clears[k].push(iso);
                result.clearedCells++;
                return;
              }
              const norm = normalizeShiftCode(rawCode);
              if (!norm) { unrecSet.add(rawCode); return; }
              if (!result.updates[k]) result.updates[k] = {};
              result.updates[k][iso] = norm;
              result.matchedCells++;
            });
          }
        }
      }

      // Fallback: Transposed format (dates down column 0/1, agent names across header row 0)
      if (result.matchedCells === 0 && result.clearedCells === 0) {
        const hdr = grid[0];
        const colAgents = {};
        hdr.forEach((cell, c) => {
          const hit = findAgent(cell);
          if (hit) colAgents[c] = hit;
        });
        if (Object.keys(colAgents).length >= 1) {
          result.format = 'Transposed';
          const colOrder = detectRowDateOrder(grid.slice(1).map((r) => r[0]), dateOrderPref);
          result.detectedDateOrder = colOrder;
          let curYear = fallbackYear;
          let prevMonth = null;
          for (let r = 1; r < grid.length; r++) {
            const row = grid[r];
            const info = parseFlexibleDateInfo(row[0], colOrder, curYear) || parseFlexibleDateInfo(row[1], colOrder, curYear);
            if (!info) continue;
            let iso = info.iso;
            if (info.hasYear) { curYear = info.year; prevMonth = info.month; }
            else {
              if (prevMonth !== null && info.month < prevMonth) curYear += 1;
              prevMonth = info.month;
              iso = `${curYear}-${pad2(info.month)}-${pad2(info.day)}`;
            }
            dateSet.add(iso);
            Object.entries(colAgents).forEach(([cStr, hit]) => {
              const c = Number(cStr);
              if (hit.offRoster) { skippedOffSet.add(hit.agent.empName); return; }
              const k = getAgentKey(hit.agent);
              const rawCode = String(row[c] || '').trim();
              if (isBlankOrDashToken(rawCode)) {
                if (!result.clears[k]) result.clears[k] = [];
                result.clears[k].push(iso);
                result.clearedCells++;
                return;
              }
              const norm = normalizeShiftCode(rawCode);
              if (!norm) { unrecSet.add(rawCode); return; }
              if (!result.updates[k]) result.updates[k] = {};
              result.updates[k][iso] = norm;
              matchedAgentSet.add(hit.agent.empName);
              result.matchedCells++;
            });
          }
        }
      }

      // Fallback: Vertical format (Date, Agent, Shift)
      if (result.matchedCells === 0 && result.clearedCells === 0 && grid[0].length >= 3) {
        result.format = 'Vertical';
        for (let r = 0; r < grid.length; r++) {
          const row = grid[r];
          let iso = null; let hit = null; let shiftCode = '';
          row.forEach((cell) => {
            if (!iso) { const d = parseFlexibleDate(cell, dateOrderPref, fallbackYear); if (d) { iso = d; return; } }
            if (!hit) { const a = findAgent(cell); if (a) { hit = a; return; } }
            if (!shiftCode) { const sc = normalizeShiftCode(cell); if (sc) shiftCode = sc; }
          });
          if (iso && hit && shiftCode) {
            if (hit.offRoster) { skippedOffSet.add(hit.agent.empName); continue; }
            const k = getAgentKey(hit.agent);
            if (!result.updates[k]) result.updates[k] = {};
            result.updates[k][iso] = shiftCode;
            matchedAgentSet.add(hit.agent.empName);
            dateSet.add(iso);
            result.matchedCells++;
          }
        }
      }

      result.dates = Array.from(dateSet).sort();
      result.matchedAgents = Array.from(matchedAgentSet);
      result.skippedOffRoster = Array.from(skippedOffSet);
      result.unmatchedAgents = Array.from(unmatchedSet).slice(0, 10);
      result.unrecognizedCodes = Array.from(unrecSet).slice(0, 12);
      result.unparsedHeaders = Array.from(unparsedHeaderSet).slice(0, 10);
      result.duplicateDates = Array.from(dupDateSet).sort().slice(0, 8);
      if (result.duplicateDates.length > 0) {
        result.warnings.push(`Duplicate date column(s) found (${result.duplicateDates.map(formatIsoToDmy).join(', ')}) — rightmost column wins.`);
      }
      return result;
    }

    /* =========================================================================
       6. HOLIDAY CALENDAR FETCH, ICS IMPORT & BOOT SNAPSHOT MIGRATION
       ========================================================================= */
    function normalizeHolidaysList(rawList) {
      const byIso = new Map();
      (Array.isArray(rawList) ? rawList : []).forEach((h) => {
        if (!h || !h.iso || !/^\d{4}-\d{2}-\d{2}$/.test(String(h.iso))) return;
        const iso = String(h.iso).trim();
        const name = String(h.name || 'Holiday').trim();
        const type = String(h.type || 'MH').toUpperCase() === 'OH' ? 'OH' : 'MH';
        const source = String(h.source || 'Calendar').trim();
        if (!byIso.has(iso)) byIso.set(iso, { iso, name, type, source });
      });
      return Array.from(byIso.values()).sort((a, b) => a.iso.localeCompare(b.iso));
    }

    function buildDefaultHolidays() {
      return normalizeHolidaysList(BUILTIN_KARNATAKA_HOLIDAYS);
    }

    function classifyHolidayTypeByName(name) {
      const low = String(name || '').toLowerCase();
      const mandatoryKeywords = ['republic day', 'independence day', 'gandhi jayanti', 'christmas day', 'may day', 'labour day', 'diwali', 'deepavali', 'ugadi', 'rajyotsava', 'ganesh chaturthi', 'eid-ul-fitr', 'ramzan', 'ayudha puja', 'maha navami'];
      if (mandatoryKeywords.some((k) => low.includes(k))) return 'MH';
      return 'OH';
    }

    function parseIcsHolidays(icsText) {
      const raw = String(icsText || '').replace(/\r?\n[ \t]/g, '');
      const events = raw.split(/BEGIN:VEVENT/i).slice(1);
      const out = [];
      events.forEach((ev) => {
        const dtMatch = /DTSTART[^:]*:(\d{4})(\d{2})(\d{2})/i.exec(ev);
        const sumMatch = /SUMMARY[^:]*:([^\r\n]+)/i.exec(ev);
        if (!dtMatch || !sumMatch) return;
        const iso = `${dtMatch[1]}-${dtMatch[2]}-${dtMatch[3]}`;
        const name = sumMatch[1].replace(/\\,/g, ',').replace(/\\n/g, ' ').trim();
        const descMatch = /DESCRIPTION[^:]*:([^\r\n]+)/i.exec(ev);
        const desc = descMatch ? descMatch[1].toLowerCase() : '';
        const type = (desc.includes('optional') || desc.includes('restricted') || name.toLowerCase().includes('optional'))
          ? 'OH'
          : classifyHolidayTypeByName(name);
        out.push({ iso, name, type, source: 'ICS Import' });
      });
      return normalizeHolidaysList(out);
    }

    async function fetchLiveCalendarHolidays(year) {
      const yr = Number(year) || 2026;
      const builtInForYear = BUILTIN_KARNATAKA_HOLIDAYS.filter((h) => h.iso.startsWith(`${yr}-`));
      const fixedFallbacks = [
        { iso: `${yr}-01-01`, name: "New Year's Day", type: 'OH', source: 'India Standard' },
        { iso: `${yr}-01-26`, name: 'Republic Day', type: 'MH', source: 'India Standard' },
        { iso: `${yr}-05-01`, name: 'May Day / Labour Day', type: 'MH', source: 'India Standard' },
        { iso: `${yr}-08-15`, name: 'Independence Day', type: 'MH', source: 'India Standard' },
        { iso: `${yr}-10-02`, name: 'Gandhi Jayanti', type: 'MH', source: 'India Standard' },
        { iso: `${yr}-11-01`, name: 'Kannada Rajyotsava', type: 'MH', source: 'Karnataka Standard' },
        { iso: `${yr}-12-24`, name: 'Christmas Eve', type: 'OH', source: 'India Standard' },
        { iso: `${yr}-12-25`, name: 'Christmas Day', type: 'MH', source: 'India Standard' }
      ];
      let liveItems = [];
      let usedLiveApi = false;
      try {
        const resp = await fetch(`https://date.nager.at/api/v3/PublicHolidays/${yr}/IN`, { cache: 'no-store' });
        if (resp.ok) {
          const data = await resp.json();
          if (Array.isArray(data) && data.length > 0) {
            usedLiveApi = true;
            liveItems = data
              .filter((d) => d && d.date && /^\d{4}-\d{2}-\d{2}$/.test(d.date))
              .map((d) => {
                const name = String(d.name || d.localName || 'Holiday').trim();
                return { iso: d.date, name, type: classifyHolidayTypeByName(name), source: 'Live API' };
              });
          }
        }
      } catch (e) {
        usedLiveApi = false;
      }
      const combined = builtInForYear.length > 0
        ? liveItems.concat(builtInForYear)
        : fixedFallbacks.concat(liveItems);
      return { holidays: normalizeHolidaysList(combined), usedLiveApi };
    }

    // One-time safe migration: applies published snapshots to all browsers, supports ?reset=1,
    // and clears stale default teammate caches without wiping an Admin's manually imported data.
    function runBootMigration() {
      const info = { appliedSnapshot: false, hasSnapshot: false, publishedAt: '', forcedReset: false };
      try {
        const params = new URLSearchParams(window.location.search || '');
        const forceReset = params.get('reset') === '1';
        if (forceReset) {
          info.forcedReset = true;
          try {
            params.delete('reset');
            const qs = params.toString();
            const cleanUrl = `${window.location.pathname}${qs ? `?${qs}` : ''}${window.location.hash || ''}`;
            window.history.replaceState(null, '', cleanUrl);
          } catch (e) {}
        }

        const snap = (typeof window !== 'undefined' && window.__VCIP_SNAPSHOT__ && typeof window.__VCIP_SNAPSHOT__ === 'object')
          ? window.__VCIP_SNAPSHOT__
          : null;
        if (snap && snap.version) {
          info.hasSnapshot = true;
          info.publishedAt = String(snap.publishedAt || '');
        }

        const savedSnapVer = Number(localStorage.getItem(STORAGE_KEYS.SNAPSHOT_VERSION) || 0);
        const snapVer = snap ? Number(snap.version || 0) : 0;
        const needsBuildUpgrade = !localStorage.getItem(STORAGE_KEYS.BUILD_REFRESH);

        if (snap && Array.isArray(snap.agents) && snap.agents.length > 0 && (forceReset || needsBuildUpgrade || snapVer > savedSnapVer)) {
          const nextAgents = normalizeLoadedAgents(snap.agents);
          const nextCells = (snap.cells && typeof snap.cells === 'object' && Object.keys(snap.cells).length > 0)
            ? JSON.parse(JSON.stringify(snap.cells))
            : buildDefaultCells(nextAgents);
          REMOVED_EMP_IDS.forEach((id) => { delete nextCells[id]; });
          const nextHolidays = (Array.isArray(snap.holidays) && snap.holidays.length > 0)
            ? normalizeHolidaysList(snap.holidays)
            : buildDefaultHolidays();
          localStorage.setItem(STORAGE_KEYS.AGENTS, JSON.stringify(nextAgents));
          localStorage.setItem(STORAGE_KEYS.CELLS, JSON.stringify(nextCells));
          localStorage.setItem(STORAGE_KEYS.HOLIDAYS, JSON.stringify(nextHolidays));
          if (typeof snap.sheetUrl === 'string' && snap.sheetUrl.trim()) {
            localStorage.setItem(STORAGE_KEYS.SHEET_URL, snap.sheetUrl.trim());
          }
          localStorage.setItem(STORAGE_KEYS.LAST_SYNC, String(snap.lastSyncStr || `Published · ${info.publishedAt}`));
          localStorage.setItem(STORAGE_KEYS.SNAPSHOT_VERSION, String(snapVer));
          localStorage.setItem(STORAGE_KEYS.TOPPED_UP, '1');
          localStorage.setItem(STORAGE_KEYS.BUILD_REFRESH, 'v4');

          const existingReqs = safeParseJson(localStorage.getItem(STORAGE_KEYS.REQUESTS), null);
          if (Array.isArray(existingReqs)) {
            const filteredReqs = existingReqs.filter((r) => r && !REMOVED_EMP_IDS.has(String(r.agentKey || '').toUpperCase()));
            localStorage.setItem(STORAGE_KEYS.REQUESTS, JSON.stringify(filteredReqs));
          }

          const savedAgentEmail = normalizeEmail(localStorage.getItem(STORAGE_KEYS.AGENT_SESSION_EMAIL) || '');
          if (savedAgentEmail && !nextAgents.some((a) => a.inRoster !== false && emailsMatchLoosely(a.email, savedAgentEmail))) {
            localStorage.removeItem(STORAGE_KEYS.AGENT_SESSION_EMAIL);
          }
          info.appliedSnapshot = true;
          return info;
        }
        // Always strip removed Emp IDs from any existing saved cells/requests
        const curCells = safeParseJson(localStorage.getItem(STORAGE_KEYS.CELLS), null);
        if (curCells && typeof curCells === 'object') {
          let touched = false;
          REMOVED_EMP_IDS.forEach((id) => { if (curCells[id]) { delete curCells[id]; touched = true; } });
          if (touched) localStorage.setItem(STORAGE_KEYS.CELLS, JSON.stringify(curCells));
        }

        if (forceReset) {
          const freshAgents = buildDefaultAgents();
          localStorage.setItem(STORAGE_KEYS.AGENTS, JSON.stringify(freshAgents));
          localStorage.setItem(STORAGE_KEYS.CELLS, JSON.stringify(buildDefaultCells(freshAgents)));
          localStorage.setItem(STORAGE_KEYS.HOLIDAYS, JSON.stringify(buildDefaultHolidays()));
          localStorage.setItem(STORAGE_KEYS.LAST_SYNC, 'Ready');
          localStorage.setItem(STORAGE_KEYS.TOPPED_UP, '1');
          localStorage.setItem(STORAGE_KEYS.BUILD_REFRESH, 'v4');
          return info;
        }
      } catch (e) {}
      return info;
    }

    const BOOT_SYNC_INFO = runBootMigration();

    /* =========================================================================
       7. REUSABLE UI COMPONENTS
       ========================================================================= */
    class DashboardErrorBoundary extends React.Component {
      constructor(props) {
        super(props);
        this.state = { hasError: false, message: '' };
      }
      static getDerivedStateFromError(error) {
        return { hasError: true, message: String((error && error.message) || error || 'Unexpected error') };
      }
      componentDidCatch(error) {
        console.error('VCIP Roster runtime error:', error);
      }
      render() {
        if (this.state.hasError) {
          return (
            <div className="min-h-screen flex items-center justify-center p-6">
              <div className="max-w-md w-full rounded-3xl border border-red-200 bg-white dark:bg-slate-900 dark:border-red-900/50 p-6 shadow-xl space-y-4">
                <h2 className="text-xl font-extrabold text-red-600 dark:text-red-400">Something went wrong</h2>
                <p className="text-xs text-slate-600 dark:text-slate-300 break-words">{this.state.message}</p>
                <div className="flex gap-2">
                  <button type="button" onClick={() => window.location.reload()} className="px-4 py-2 rounded-xl bg-indigo-600 text-white text-xs font-extrabold">
                    Reload Dashboard
                  </button>
                  <button type="button" onClick={() => this.setState({ hasError: false, message: '' })} className="px-4 py-2 rounded-xl border border-slate-300 text-xs font-bold">
                    Try Again
                  </button>
                </div>
              </div>
            </div>
          );
        }
        return this.props.children;
      }
    }

    function MemberAvatar({ name, seed, sizeCls = 'w-9 h-9 text-xs' }) {
      const grad = AVATAR_GRADIENTS[hashString(seed || name) % AVATAR_GRADIENTS.length];
      return (
        <div className={`${sizeCls} rounded-full bg-gradient-to-br ${grad} text-white font-extrabold flex items-center justify-center shrink-0 shadow-sm`}>
          {getInitials(name)}
        </div>
      );
    }

    function ShiftCodeGuide({ isDark }) {
      const items = ['M', 'C', 'TR', 'WO', 'PL', 'SL', 'HD', 'MH', 'OH'];
      return (
        <div className="flex flex-wrap items-center gap-1.5 text-[10px]">
          <span className={`font-extrabold uppercase tracking-wider mr-1 ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>Legend:</span>
          {items.map((c) => {
            const m = SHIFT_META[c];
            return (
              <span key={c} className={`inline-flex items-center gap-1 px-2 py-0.5 rounded-full border font-bold ${isDark ? m.badgeDark : m.badgeLight}`}>
                <span className="font-extrabold">{m.code}</span>
                <span className="opacity-85">{m.shortLabel}</span>
              </span>
            );
          })}
        </div>
      );
    }

    function MonthlyPagesBar({ selectedMonthIso, onChangeMonthIso, isDark }) {
      const curYear = Number(String(selectedMonthIso || '2026-12').slice(0, 4)) || 2026;
      const curMonth = Number(String(selectedMonthIso || '2026-12').slice(5, 7)) || 12;
      return (
        <div className={`rounded-2xl border p-2.5 flex flex-wrap items-center gap-2 ${isDark ? 'bg-slate-900/80 border-slate-800' : 'bg-white/90 border-slate-200'}`}>
          <select
            aria-label="Select year"
            value={curYear}
            onChange={(e) => onChangeMonthIso(`${e.target.value}-${pad2(curMonth)}`)}
            className={`px-2.5 py-1.5 rounded-xl border text-xs font-extrabold ${isDark ? 'bg-slate-800 border-slate-700 text-slate-100' : 'bg-slate-50 border-slate-300 text-slate-900'}`}
          >
            {AVAILABLE_YEARS.map((y) => <option key={y} value={y}>{y}</option>)}
          </select>
          <div className="flex-1 flex items-center gap-1 overflow-x-auto nice-scroll pb-0.5">
            {MONTH_SHORT.map((mn, idx) => {
              const iso = `${curYear}-${pad2(idx + 1)}`;
              const active = iso === selectedMonthIso;
              return (
                <button
                  key={iso}
                  type="button"
                  onClick={() => onChangeMonthIso(iso)}
                  className={`px-2.5 py-1.5 rounded-xl text-[11px] font-bold whitespace-nowrap transition shrink-0 ${
                    active
                      ? 'bg-indigo-600 text-white shadow-sm'
                      : (isDark ? 'text-slate-300 hover:bg-slate-800' : 'text-slate-600 hover:bg-slate-100')
                  }`}
                >
                  {mn}
                </button>
              );
            })}
          </div>
        </div>
      );
    }

    function WeekStripBar({ weekStartIso, todayIso, onPrevWeek, onThisWeek, onNextWeek, viewerCells, dayCountsMap }) {
      const days = Array.from({ length: 7 }, (_, i) => addDaysIso(weekStartIso, i));
      return (
        <div className="portal-strip-bg rounded-3xl border border-indigo-900/50 p-4 sm:p-5 text-white shadow-lg">
          <div className="flex flex-wrap items-center justify-between gap-2 mb-3">
            <div className="flex items-center gap-2">
              <span className="w-2 h-2 rounded-full bg-emerald-400" />
              <span className="text-[11px] font-extrabold uppercase tracking-[0.2em] text-indigo-200">
                Week Strip · {formatIsoToPortalDate(days[0])} — {formatIsoToPortalDate(days[6])}
              </span>
            </div>
            <div className="flex items-center gap-1.5">
              <button type="button" onClick={onPrevWeek} className="px-2.5 py-1 rounded-lg bg-white/10 hover:bg-white/20 text-xs font-bold transition">←</button>
              <button type="button" onClick={onThisWeek} className="px-3 py-1 rounded-lg bg-indigo-500/40 hover:bg-indigo-500/60 text-xs font-bold transition">This Week</button>
              <button type="button" onClick={onNextWeek} className="px-2.5 py-1 rounded-lg bg-white/10 hover:bg-white/20 text-xs font-bold transition">→</button>
            </div>
          </div>

          <div className="overflow-x-auto nice-scroll pb-0.5">
            <div className="grid grid-cols-7 gap-2 min-w-[540px]">
              {days.map((iso) => {
                const dt = parseIsoUtc(iso);
                const isToday = iso === todayIso;
                const isWknd = dt.getUTCDay() === 0 || dt.getUTCDay() === 6;
                const vCode = viewerCells ? String(viewerCells[iso] || '').toUpperCase() : '';
                const meta = vCode ? getShiftMeta(vCode) : null;
                const cnt = dayCountsMap ? dayCountsMap[iso] : null;
                return (
                  <div
                    key={iso}
                    className={`rounded-2xl border p-2.5 sm:p-3 text-center flex flex-col items-center justify-between gap-2 transition ${
                      isToday
                        ? 'bg-white/15 border-indigo-400 ring-1 ring-indigo-400/70'
                        : 'bg-white/[0.06] border-white/10'
                    }`}
                  >
                    <div>
                      <div className={`text-[10px] font-extrabold uppercase tracking-wider ${isWknd ? 'text-rose-300' : 'text-slate-300'}`}>
                        {DAY_SHORT[dt.getUTCDay()]}
                      </div>
                      <div className="font-serif text-3xl sm:text-4xl leading-none mt-1 tabular-nums">{pad2(dt.getUTCDate())}</div>
                      <div className="text-[9px] uppercase tracking-wider text-slate-400 mt-0.5">
                        {MONTH_SHORT[dt.getUTCMonth()]} {dt.getUTCFullYear()}
                      </div>
                    </div>
                    {meta ? (
                      <span className={`px-2 py-0.5 rounded-full border text-[10px] font-extrabold whitespace-nowrap ${meta.pillBgDark}`}>
                        {meta.shortLabel}
                      </span>
                    ) : cnt ? (
                      <div className="flex flex-wrap justify-center gap-1 text-[9px] font-extrabold">
                        <span className="px-1.5 py-0.5 rounded bg-emerald-200 text-emerald-950">{cnt.maker}M</span>
                        <span className="px-1.5 py-0.5 rounded bg-amber-200 text-amber-950">{cnt.checker}C</span>
                      </div>
                    ) : (
                      <span className="text-[10px] opacity-40">—</span>
                    )}
                  </div>
                );
              })}
            </div>
          </div>
        </div>
      );
    }

    function PublishedRosterBoard({
      weekTitle, weekIsos, publishedByLabel, publishedAtStr,
      rosterAgents, cells, currentViewerKey, isAdmin, isDark,
      minHc, holidaysMap, onOpenHolidaySchedule,
      onCellChange, onClickAgentName, onOpenFillWeek, onRemoveWeek, onPublishNew
    }) {
      const [confirmRemove, setConfirmRemove] = useState(false);

      const boardSurface = isDark
        ? 'bg-[#0b101b] border-slate-800/90 text-slate-100'
        : 'bg-white border-slate-200 text-slate-900';

      const colTotals = useMemo(() => {
        return weekIsos.map((iso) => calcDayStats(cells, rosterAgents, iso));
      }, [weekIsos, cells, rosterAgents]);

      return (
        <div className={`rounded-3xl border overflow-hidden shadow-xl ${boardSurface}`}>
          <div className={`px-5 py-4 border-b flex flex-wrap items-start justify-between gap-3 ${isDark ? 'border-slate-800' : 'border-slate-100'}`}>
            <div>
              <div className="inline-flex items-center gap-1.5 text-[10px] font-extrabold uppercase tracking-[0.2em] text-indigo-500">
                <span className="w-1.5 h-1.5 rounded-full bg-indigo-500" />
                <span>Published Roster</span>
              </div>
              <h3 className="font-serif text-2xl sm:text-3xl tracking-tight mt-0.5">{weekTitle}</h3>
              <p className={`text-[11px] mt-0.5 ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>
                {publishedByLabel} · {publishedAtStr || 'Live'}
              </p>
            </div>
            {isAdmin && (
              <div className="flex flex-wrap items-center gap-2">
                {onOpenFillWeek && (
                  <button type="button" onClick={onOpenFillWeek} className={`px-3 py-1.5 rounded-xl border text-xs font-bold transition ${isDark ? 'bg-slate-800 border-slate-700 hover:bg-slate-700 text-slate-200' : 'bg-slate-50 border-slate-200 hover:bg-slate-100 text-slate-700'}`}>
                    + Fill Week
                  </button>
                )}
                {onPublishNew && (
                  <button type="button" onClick={onPublishNew} className="px-3.5 py-1.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-extrabold transition">
                    Publish New Roster →
                  </button>
                )}
                {onRemoveWeek && !confirmRemove && (
                  <button type="button" onClick={() => setConfirmRemove(true)} className="px-3 py-1.5 rounded-xl border border-red-500/40 bg-red-500/10 hover:bg-red-500/20 text-red-500 text-xs font-extrabold transition">
                    Remove
                  </button>
                )}
                {onRemoveWeek && confirmRemove && (
                  <div className="inline-flex items-center gap-1.5">
                    <button type="button" onClick={() => { setConfirmRemove(false); onRemoveWeek(); }} className="px-3 py-1.5 rounded-xl bg-red-600 hover:bg-red-500 text-white text-xs font-extrabold transition">
                      Confirm Clear
                    </button>
                    <button type="button" onClick={() => setConfirmRemove(false)} className={`px-2.5 py-1.5 rounded-xl border text-xs font-bold transition ${isDark ? 'border-slate-700 text-slate-300' : 'border-slate-300 text-slate-700'}`}>
                      Cancel
                    </button>
                  </div>
                )}
              </div>
            )}
          </div>

          <div className={`px-5 py-2.5 border-b flex flex-wrap items-center justify-between gap-2 ${isDark ? 'border-slate-800/80 bg-slate-900/50' : 'border-slate-100 bg-slate-50/70'}`}>
            <ShiftCodeGuide isDark={isDark} />
            {isAdmin && (
              <span className="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full border border-emerald-500/35 bg-emerald-500/10 text-emerald-700 dark:text-emerald-300 text-[10px] font-extrabold">
                <span className="w-1.5 h-1.5 rounded-full bg-emerald-500" />
                <span>Editor Mode · Click any shift pill to edit</span>
              </span>
            )}
          </div>

          <div className="overflow-x-auto nice-scroll">
            <table className="w-full min-w-[760px] text-left border-collapse">
              <thead>
                <tr className={`border-b text-[10px] font-extrabold uppercase tracking-wider ${isDark ? 'border-slate-800 text-slate-400 bg-slate-900/40' : 'border-slate-200 text-slate-500 bg-slate-50'}`}>
                  <th className={`py-3 px-4 sticky left-0 z-10 min-w-[190px] ${isDark ? 'bg-[#0e1525]' : 'bg-slate-50'}`}>Agent</th>
                  {weekIsos.map((iso) => {
                    const dt = parseIsoUtc(iso);
                    const wknd = dt.getUTCDay() === 0 || dt.getUTCDay() === 6;
                    const hol = holidaysMap && holidaysMap[iso];
                    return (
                      <th key={iso} className="py-3 px-2 text-center align-top">
                        <div className={wknd ? 'text-rose-400' : ''}>{DAY_SHORT[dt.getUTCDay()].toUpperCase()}</div>
                        <div className="text-[9px] font-medium opacity-75 mt-0.5 tabular-nums">{formatIsoToPortalDate(iso)}</div>
                        {hol && (
                          <button
                            type="button"
                            title={`${hol.name} (${hol.type === 'OH' ? 'Optional' : 'Mandatory'} Holiday)${isAdmin ? ' — Click to schedule agents' : ''}`}
                            onClick={() => isAdmin && onOpenHolidaySchedule && onOpenHolidaySchedule(hol)}
                            className={`mt-1 inline-flex items-center px-1.5 py-0.5 rounded text-[8px] font-extrabold tracking-wide border ${
                              hol.type === 'OH'
                                ? 'bg-fuchsia-500/20 text-fuchsia-400 border-fuchsia-500/40'
                                : 'bg-purple-500/20 text-purple-400 border-purple-500/40'
                            } ${isAdmin ? 'cursor-pointer hover:brightness-110' : 'cursor-default'}`}
                          >
                            {hol.type}
                          </button>
                        )}
                      </th>
                    );
                  })}
                  <th className="py-3 px-3 text-center">M / C / WO</th>
                </tr>
              </thead>
              <tbody className={`divide-y ${isDark ? 'divide-slate-800/70' : 'divide-slate-100'}`}>
                {rosterAgents.map((ag) => {
                  const key = getAgentKey(ag);
                  const isYou = currentViewerKey && key === currentViewerKey;
                  const st = calcAgentStatsForDates(cells, key, weekIsos);
                  return (
                    <tr
                      key={key}
                      className={`transition ${
                        isYou
                          ? (isDark ? 'bg-indigo-500/15 ring-1 ring-inset ring-indigo-500/40' : 'bg-indigo-50/90')
                          : (isDark ? 'hover:bg-white/[0.03]' : 'hover:bg-slate-50/80')
                      }`}
                    >
                      <td className={`py-2.5 px-4 sticky left-0 z-10 ${isYou ? (isDark ? 'bg-[#121a33]' : 'bg-indigo-50') : (isDark ? 'bg-[#0b101b]' : 'bg-white')}`}>
                        <button
                          type="button"
                          onClick={() => onClickAgentName && onClickAgentName(ag)}
                          className="flex items-center gap-2.5 text-left group w-full"
                        >
                          <MemberAvatar name={ag.empName} seed={key} sizeCls="w-8 h-8 text-[10px]" />
                          <div className="min-w-0">
                            <div className="flex items-center gap-1.5">
                              <span className="text-xs font-extrabold truncate group-hover:text-indigo-500 transition">{ag.empName}</span>
                              {isYou && (
                                <span className="px-1.5 py-0.5 rounded bg-indigo-500/20 text-indigo-400 border border-indigo-400/40 text-[8px] font-extrabold uppercase">YOU</span>
                              )}
                            </div>
                            <div className="text-[10px] opacity-55 tabular-nums">{ag.empId}</div>
                          </div>
                        </button>
                      </td>
                      {weekIsos.map((iso) => {
                        const code = String((cells[key] && cells[key][iso]) || '').toUpperCase();
                        const meta = getShiftMeta(code);
                        const pillCls = meta ? (isDark ? meta.pillBgDark : meta.pillBg) : (isDark ? 'bg-slate-800/80 text-slate-400 border-slate-700' : 'bg-slate-50 text-slate-400 border-slate-200');
                        return (
                          <td key={iso} className="py-2 px-1.5 text-center">
                            {isAdmin ? (
                              <select
                                aria-label={`${ag.empName} ${formatIsoToDmy(iso)}`}
                                value={code}
                                onChange={(e) => onCellChange && onCellChange(key, iso, e.target.value)}
                                className={`shift-pill-select w-14 py-1 px-1 rounded-lg border text-[11px] font-extrabold shadow-sm transition hover:brightness-95 ${pillCls}`}
                              >
                                <option value="">—</option>
                                {SHIFT_CODES_ORDER.map((sc) => (
                                  <option key={sc} value={sc}>{sc}</option>
                                ))}
                              </select>
                            ) : (
                              <span className={`inline-flex items-center justify-center w-14 py-1 rounded-lg border text-[11px] font-extrabold ${pillCls}`}>
                                {code || '—'}
                              </span>
                            )}
                          </td>
                        );
                      })}
                      <td className="py-2.5 px-3 text-center text-[11px] font-extrabold whitespace-nowrap tabular-nums">
                        <span className="text-emerald-500">{st.maker}</span>
                        <span className="opacity-40 mx-0.5">/</span>
                        <span className="text-amber-500">{st.checker}</span>
                        <span className="opacity-40 mx-0.5">/</span>
                        <span className={isDark ? 'text-slate-300' : 'text-slate-600'}>{st.wo}</span>
                      </td>
                    </tr>
                  );
                })}
              </tbody>
              <tfoot>
                <tr className={`border-t text-[10px] font-extrabold ${isDark ? 'border-slate-800 bg-slate-900/60 text-slate-300' : 'border-slate-200 bg-slate-50 text-slate-700'}`}>
                  <td className={`py-2.5 px-4 sticky left-0 z-10 ${isDark ? 'bg-[#0e1525]' : 'bg-slate-50'}`}>
                    Daily HC (Min {minHc})
                  </td>
                  {colTotals.map((st, idx) => {
                    const low = st.hc > 0 && st.hc < minHc;
                    return (
                      <td key={weekIsos[idx]} className="py-2.5 px-1.5 text-center tabular-nums">
                        <div className={low ? 'text-red-500' : 'text-indigo-500'}>{st.hc} HC</div>
                        <div className="text-[9px] opacity-75">
                          <span className="text-emerald-500">{st.maker}M</span> · <span className="text-amber-500">{st.checker}C</span>
                        </div>
                      </td>
                    );
                  })}
                  <td className="py-2.5 px-3 text-center text-[10px] tabular-nums">
                    {sumStatsList(colTotals).hc} HC
                  </td>
                </tr>
              </tfoot>
            </table>
          </div>
        </div>
      );
    }

    function AgentDailySchedulePanel({
      monthLabel, monthIsos, monthWeeks, agentCells, todayIso,
      holidaysMap, filter, onChangeFilter, viewMode, onChangeViewMode, isDark
    }) {
      const weekdayOrder = [
        { dow: 1, label: 'Mon' }, { dow: 2, label: 'Tue' }, { dow: 3, label: 'Wed' },
        { dow: 4, label: 'Thu' }, { dow: 5, label: 'Fri' }, { dow: 6, label: 'Sat' }, { dow: 0, label: 'Sun' }
      ];

      const calendarSlots = useMemo(() => {
        if (!monthIsos || !monthIsos.length) return [];
        const firstDow = parseIsoUtc(monthIsos[0]).getUTCDay();
        const leadingBlanks = firstDow === 0 ? 6 : firstDow - 1;
        const slots = [];
        for (let i = 0; i < leadingBlanks; i++) slots.push(null);
        monthIsos.forEach((iso) => slots.push(iso));
        while (slots.length % 7 !== 0) slots.push(null);
        return slots;
      }, [monthIsos]);

      const counts = useMemo(() => {
        const c = { all: monthIsos.length, maker: 0, checker: 0, wo: 0, sl: 0, pl: 0, tr: 0 };
        monthIsos.forEach((iso) => {
          const code = String((agentCells && agentCells[iso]) || '').toUpperCase();
          if (code === 'M' || code === 'P') c.maker++;
          else if (code === 'C') c.checker++;
          else if (code === 'WO') c.wo++;
          else if (code === 'SL') c.sl++;
          else if (code === 'PL') c.pl++;
          else if (code === 'TR') c.tr++;
        });
        return c;
      }, [monthIsos, agentCells]);

      const matchesFilter = (code) => {
        const up = String(code || '').toUpperCase();
        if (filter === 'all') return true;
        if (filter === 'maker') return up === 'M' || up === 'P';
        if (filter === 'checker') return up === 'C';
        if (filter === 'wo') return up === 'WO';
        if (filter === 'sl') return up === 'SL';
        if (filter === 'pl') return up === 'PL';
        if (filter === 'tr') return up === 'TR';
        return true;
      };

      const calendarLabel = (code) => {
        const meta = getShiftMeta(code);
        if (!meta) return '';
        if (code === 'M' || code === 'P') return 'Maker';
        if (code === 'C') return 'Checker';
        if (code === 'WO') return 'Week Off';
        if (code === 'SL') return 'Sick Leave';
        if (code === 'PL') return 'Privilege';
        if (code === 'TR') return 'Training';
        if (code === 'HD') return 'Half Day';
        if (code === 'MH') return 'Holiday';
        if (code === 'OH') return 'Opt. Hol';
        return meta.shortLabel || meta.label;
      };

      const getCalendarCellSurface = (code) => {
        const up = String(code || '').toUpperCase();
        if (isDark) {
          if (up === 'M' || up === 'P') return 'bg-[#0b221b]';
          if (up === 'C') return 'bg-[#251b08]';
          if (up === 'SL') return 'bg-[#2a0e12]';
          if (up === 'PL') return 'bg-[#241f09]';
          if (up === 'TR') return 'bg-[#0a1c2c]';
          if (up === 'HD') return 'bg-[#26160a]';
          if (up === 'MH') return 'bg-[#1c112b]';
          if (up === 'OH') return 'bg-[#24102a]';
          if (up === 'WO') return 'bg-slate-900/95';
          return 'bg-slate-900';
        }
        if (up === 'M' || up === 'P') return 'bg-emerald-50/90';
        if (up === 'C') return 'bg-amber-50/95';
        if (up === 'SL') return 'bg-red-50/95';
        if (up === 'PL') return 'bg-yellow-50';
        if (up === 'TR') return 'bg-sky-50/95';
        if (up === 'HD') return 'bg-orange-50/95';
        if (up === 'MH') return 'bg-purple-50/95';
        if (up === 'OH') return 'bg-fuchsia-50/95';
        if (up === 'WO') return 'bg-slate-50';
        return 'bg-white';
      };

      const weekColumns = useMemo(() => {
        return (monthWeeks || []).map((wk) => {
          const byDow = {};
          const wSt = { maker: 0, checker: 0, wo: 0, sl: 0, pl: 0, tr: 0 };
          wk.dates.forEach((iso) => {
            const dow = parseIsoUtc(iso).getUTCDay();
            byDow[dow] = iso;
            const c = String((agentCells && agentCells[iso]) || '').toUpperCase();
            if (c === 'M' || c === 'P') wSt.maker++;
            else if (c === 'C') wSt.checker++;
            else if (c === 'WO') wSt.wo++;
            else if (c === 'SL') wSt.sl++;
            else if (c === 'PL') wSt.pl++;
            else if (c === 'TR') wSt.tr++;
          });
          return { ...wk, byDow, stats: wSt };
        });
      }, [monthWeeks, agentCells]);

      const btnSec = isDark ? 'bg-slate-800 border-slate-700 text-slate-300 hover:bg-slate-700' : 'bg-white border-slate-300 text-slate-700 hover:bg-slate-50';
      const cardCls = isDark ? 'bg-slate-900/90 border-slate-800' : 'bg-white border-slate-200';

      return (
        <div className={`rounded-3xl border p-4 sm:p-5 space-y-4 shadow-sm ${cardCls}`}>
          <div className="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 className="text-base sm:text-lg font-extrabold">{monthLabel} — Daily Schedule</h3>
              <p className={`text-[11px] ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>
                Exact dd/mm/yyyy dates · Maker (emerald), Checker (amber), SL (red), PL (yellow).
              </p>
            </div>
            <div className={`inline-flex p-1 rounded-xl border ${isDark ? 'bg-slate-950/60 border-slate-800' : 'bg-slate-100 border-slate-200'}`}>
              <button type="button" onClick={() => onChangeViewMode('table')} className={`px-2.5 py-1 rounded-lg text-[11px] font-bold transition ${viewMode === 'table' ? 'bg-indigo-600 text-white' : (isDark ? 'text-slate-300' : 'text-slate-600')}`}>
                Week Table
              </button>
              <button type="button" onClick={() => onChangeViewMode('grid')} className={`px-2.5 py-1 rounded-lg text-[11px] font-bold transition ${viewMode === 'grid' ? 'bg-indigo-600 text-white' : (isDark ? 'text-slate-300' : 'text-slate-600')}`}>
                Calendar Grid
              </button>
            </div>
          </div>

          <div className="flex flex-wrap gap-1.5">
            {[
              { id: 'all', label: `All Days (${counts.all})`, act: 'bg-indigo-600 text-white border-indigo-600' },
              { id: 'maker', label: `Maker (${counts.maker})`, act: 'bg-emerald-600 text-white border-emerald-600' },
              { id: 'checker', label: `Checker (${counts.checker})`, act: 'bg-amber-500 text-white border-amber-500' },
              { id: 'wo', label: `Week Off (${counts.wo})`, act: 'bg-slate-700 text-white border-slate-700' },
              { id: 'sl', label: `Sick Leave (${counts.sl})`, act: 'bg-red-600 text-white border-red-600' },
              { id: 'pl', label: `Privilege Leave (${counts.pl})`, act: 'bg-yellow-400 text-yellow-950 border-yellow-500' },
              { id: 'tr', label: `Training (${counts.tr})`, act: 'bg-sky-600 text-white border-sky-600' }
            ].map((f) => (
              <button key={f.id} type="button" onClick={() => onChangeFilter(f.id)} className={`px-2.5 py-1 rounded-full border text-[11px] font-bold transition ${filter === f.id ? f.act : btnSec}`}>
                {f.label}
              </button>
            ))}
          </div>

          {viewMode === 'table' ? (
            <div className="overflow-x-auto nice-scroll rounded-2xl border border-slate-300/50 dark:border-slate-700">
              <table className="w-full min-w-[700px] border-collapse text-left">
                <thead>
                  <tr className={`border-b text-[11px] font-extrabold ${isDark ? 'bg-slate-800/80 border-slate-700 text-slate-200' : 'bg-slate-100 border-slate-200 text-slate-700'}`}>
                    <th className="py-2.5 px-3 border-r border-slate-300/40 dark:border-slate-700 w-16">Day</th>
                    {weekColumns.map((wc) => (
                      <th key={wc.weekNum} className="py-2.5 px-3 border-r last:border-r-0 border-slate-300/40 dark:border-slate-700">
                        <div>{wc.label}</div>
                        <div className="text-[9px] font-medium opacity-70">{formatIsoToShortDmy(wc.startIso)} – {formatIsoToShortDmy(wc.endIso)}</div>
                      </th>
                    ))}
                  </tr>
                </thead>
                <tbody className="divide-y divide-slate-300/40 dark:divide-slate-700">
                  {weekdayOrder.map((wd) => {
                    const isWknd = wd.dow === 0 || wd.dow === 6;
                    return (
                      <tr key={wd.dow}>
                        <td className={`py-2 px-3 border-r border-slate-300/40 dark:border-slate-700 text-xs font-extrabold ${isWknd ? 'text-rose-500' : (isDark ? 'text-slate-300' : 'text-slate-700')}`}>
                          {wd.label}
                        </td>
                        {weekColumns.map((wc) => {
                          const iso = wc.byDow[wd.dow];
                          if (!iso) {
                            return <td key={wc.weekNum} className={`border-r last:border-r-0 border-slate-300/40 dark:border-slate-700 ${isDark ? 'bg-slate-950/35' : 'bg-slate-50/70'}`} />;
                          }
                          const code = String((agentCells && agentCells[iso]) || '').toUpperCase();
                          const meta = getShiftMeta(code);
                          const isToday = iso === todayIso;
                          const hol = holidaysMap && holidaysMap[iso];
                          const activeMatch = matchesFilter(code);
                          return (
                            <td
                              key={wc.weekNum}
                              className={`py-2 px-2 border-r last:border-r-0 border-slate-300/40 dark:border-slate-700 align-top transition ${getCalendarCellSurface(code)} ${isToday ? 'ring-2 ring-inset ring-indigo-500' : ''} ${!activeMatch ? 'opacity-25' : ''}`}
                            >
                              <div className="flex items-center justify-between gap-1 mb-1">
                                <span className={`text-[10px] font-bold tabular-nums ${isToday ? 'text-indigo-600 dark:text-indigo-300' : (isDark ? 'text-slate-300' : 'text-slate-700')}`}>
                                  {formatIsoToDmy(iso)}
                                </span>
                                {isToday && (
                                  <span className="px-1 py-0.5 rounded bg-indigo-600 text-white text-[8px] font-extrabold leading-none">TODAY</span>
                                )}
                              </div>
                              {hol && (
                                <div
                                  title={`${hol.name} (${hol.type === 'OH' ? 'Optional' : 'Mandatory'})`}
                                  className={`mb-1 px-1 py-0.5 rounded text-[8px] font-extrabold truncate border ${
                                    hol.type === 'OH'
                                      ? (isDark ? 'bg-fuchsia-500/20 text-fuchsia-200 border-fuchsia-500/40' : 'bg-fuchsia-100 text-fuchsia-900 border-fuchsia-300')
                                      : (isDark ? 'bg-purple-500/20 text-purple-200 border-purple-500/40' : 'bg-purple-100 text-purple-900 border-purple-300')
                                  }`}
                                >
                                  {hol.type}: {hol.name}
                                </div>
                              )}
                              {meta ? (
                                <div className={`w-full px-1.5 py-0.5 rounded-md border text-[10px] font-bold inline-flex items-center justify-center gap-1 whitespace-nowrap ${isDark ? meta.badgeDark : meta.badgeLight}`}>
                                  <span className={`w-1.5 h-1.5 rounded-full shrink-0 ${meta.dot}`} />
                                  <span>{calendarLabel(code)}</span>
                                </div>
                              ) : (
                                <span className="text-[10px] opacity-40">—</span>
                              )}
                            </td>
                          );
                        })}
                      </tr>
                    );
                  })}
                </tbody>
                <tfoot>
                  <tr className={`border-t text-[10px] font-bold ${isDark ? 'bg-slate-800/70 border-slate-700' : 'bg-slate-50 border-slate-200'}`}>
                    <td className="py-2 px-3 border-r border-slate-300/40 dark:border-slate-700 font-extrabold">Totals</td>
                    {weekColumns.map((wc) => (
                      <td key={wc.weekNum} className="py-2 px-2 border-r last:border-r-0 border-slate-300/40 dark:border-slate-700 leading-relaxed">
                        <div className="flex flex-wrap gap-x-2 gap-y-0.5">
                          <span className="text-emerald-600 dark:text-emerald-300">M:{wc.stats.maker}</span>
                          <span className="text-amber-600 dark:text-amber-300">C:{wc.stats.checker}</span>
                          <span className="text-red-600 dark:text-red-300">SL:{wc.stats.sl}</span>
                          <span className="text-yellow-700 dark:text-yellow-300">PL:{wc.stats.pl}</span>
                          <span className="opacity-75">WO:{wc.stats.wo}</span>
                          {wc.stats.tr > 0 && <span className="text-sky-600 dark:text-sky-300">TR:{wc.stats.tr}</span>}
                        </div>
                        <div className="text-[9px] text-indigo-600 dark:text-indigo-300 font-extrabold mt-0.5">M+C: {wc.stats.maker + wc.stats.checker}</div>
                      </td>
                    ))}
                  </tr>
                </tfoot>
              </table>
            </div>
          ) : (
            <div className="overflow-x-auto nice-scroll rounded-2xl border border-slate-300/60 dark:border-slate-700">
              <div className="min-w-[660px]">
                <div className={`grid grid-cols-7 gap-px border-b ${isDark ? 'bg-slate-700 border-slate-700' : 'bg-slate-200 border-slate-200'}`}>
                  {weekdayOrder.map((wd) => {
                    const isWknd = wd.dow === 0 || wd.dow === 6;
                    return (
                      <div key={wd.dow} className={`py-2 px-2 text-center text-[11px] font-extrabold uppercase tracking-wider ${isDark ? 'bg-slate-800/90' : 'bg-slate-50'} ${isWknd ? 'text-rose-500' : (isDark ? 'text-slate-200' : 'text-slate-700')}`}>
                        {wd.label}
                      </div>
                    );
                  })}
                </div>
                <div className={`grid grid-cols-7 gap-px ${isDark ? 'bg-slate-700/80' : 'bg-slate-200'}`}>
                  {calendarSlots.map((iso, idx) => {
                    if (!iso) {
                      return <div key={`blank-${idx}`} className={`min-h-[96px] sm:min-h-[108px] ${isDark ? 'bg-slate-950/50' : 'bg-slate-50/75'}`} />;
                    }
                    const dt = parseIsoUtc(iso);
                    const code = String((agentCells && agentCells[iso]) || '').toUpperCase();
                    const meta = getShiftMeta(code);
                    const isToday = iso === todayIso;
                    const hol = holidaysMap && holidaysMap[iso];
                    const isWknd = dt.getUTCDay() === 0 || dt.getUTCDay() === 6;
                    const activeMatch = matchesFilter(code);
                    return (
                      <div
                        key={iso}
                        className={`min-h-[96px] sm:min-h-[108px] p-2 sm:p-2.5 flex flex-col justify-between gap-2 transition ${getCalendarCellSurface(code)} ${isToday ? 'ring-2 ring-inset ring-indigo-500 z-10' : ''} ${!activeMatch ? 'opacity-25' : ''}`}
                      >
                        <div className="space-y-1">
                          <div className="flex items-start justify-between gap-1">
                            <div>
                              <div className={`text-lg sm:text-xl font-extrabold leading-none tabular-nums ${isToday ? 'text-indigo-600 dark:text-indigo-300' : isWknd ? 'text-rose-500' : (isDark ? 'text-slate-100' : 'text-slate-900')}`}>
                                {pad2(dt.getUTCDate())}
                              </div>
                              <div className={`text-[9px] sm:text-[10px] font-medium mt-0.5 tabular-nums ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>
                                {formatIsoToDmy(iso)}
                              </div>
                            </div>
                            {isToday && (
                              <span className="px-1.5 py-0.5 rounded-md bg-indigo-600 text-white text-[8px] font-extrabold tracking-wide shrink-0">TODAY</span>
                            )}
                          </div>
                          {hol && (
                            <div
                              title={`${hol.name} (${hol.type === 'OH' ? 'Optional Holiday' : 'Mandatory Holiday'})`}
                              className={`px-1.5 py-0.5 rounded-md border text-[8px] font-extrabold truncate ${
                                hol.type === 'OH'
                                  ? (isDark ? 'bg-fuchsia-500/20 text-fuchsia-200 border-fuchsia-500/40' : 'bg-fuchsia-100 text-fuchsia-900 border-fuchsia-300')
                                  : (isDark ? 'bg-purple-500/20 text-purple-200 border-purple-500/40' : 'bg-purple-100 text-purple-900 border-purple-300')
                              }`}
                            >
                              {hol.type} · {hol.name}
                            </div>
                          )}
                        </div>
                        {meta ? (
                          <div className={`w-full px-1.5 py-1 rounded-lg border text-[10px] font-bold inline-flex items-center justify-center gap-1 whitespace-nowrap ${isDark ? meta.badgeDark : meta.badgeLight}`}>
                            <span className={`w-1.5 h-1.5 rounded-full shrink-0 ${meta.dot}`} />
                            <span>{calendarLabel(code)} ({meta.code})</span>
                          </div>
                        ) : (
                          <div className="text-[10px] opacity-35 text-center">—</div>
                        )}
                      </div>
                    );
                  })}
                </div>
              </div>
            </div>
          )}

          <div className={`rounded-2xl border px-3.5 py-2.5 flex flex-wrap items-center gap-3 text-xs font-extrabold ${isDark ? 'bg-slate-950/60 border-slate-800' : 'bg-slate-50 border-slate-200'}`}>
            <span className="opacity-70">{monthLabel} Totals:</span>
            <span className="text-emerald-600 dark:text-emerald-300">Maker: {counts.maker}</span>
            <span className="text-amber-600 dark:text-amber-300">Checker: {counts.checker}</span>
            <span className="text-indigo-600 dark:text-indigo-300">M+C: {counts.maker + counts.checker}</span>
            <span className="text-red-600 dark:text-red-300">SL: {counts.sl}</span>
            <span className="text-yellow-700 dark:text-yellow-300">PL: {counts.pl}</span>
            <span className={isDark ? 'text-slate-300' : 'text-slate-700'}>WO: {counts.wo}</span>
          </div>
        </div>
      );
    }

    function AgentDateOnlyPanel({ agent, cells, monthLabel, monthIsos, yearIsos, year, isDark }) {
      const [scope, setScope] = useState('month');
      const [filter, setFilter] = useState('all');
      const [copied, setCopied] = useState(false);

      const agKey = getAgentKey(agent);
      const activeIsos = scope === 'year' ? yearIsos : monthIsos;
      const stats = useMemo(() => calcAgentStatsForDates(cells, agKey, activeIsos), [cells, agKey, activeIsos]);
      const buckets = useMemo(() => buildAgentDateBuckets(cells, agKey, activeIsos), [cells, agKey, activeIsos]);

      const handleCopyDates = () => {
        const fmt = (arr) => arr.length ? arr.map((e) => `${e.dmy} (${e.dayShort})`).join(', ') : 'None';
        const lines = [
          `${agent.empName} (${agent.empId}) — ${scope === 'year' ? `Full Year ${year}` : monthLabel}`,
          `Maker (${stats.maker}): ${fmt(buckets.maker)}`,
          `Checker (${stats.checker}): ${fmt(buckets.checker)}`,
          `Total M+C (${stats.mcTotal}): ${fmt(buckets.mc)}`,
          `PL (${stats.pl}): ${fmt(buckets.pl)}`,
          `SL (${stats.sl}): ${fmt(buckets.sl)}`,
          `WO (${stats.wo}): ${fmt(buckets.wo)}`,
          `Sat/Sun WO (${stats.weekendWo} | ${stats.satWo}S/${stats.sunWo}U): ${fmt(buckets.weekendWo)}`
        ];
        if (copyTextSafe(lines.join('\n'))) {
          setCopied(true);
          setTimeout(() => setCopied(false), 1800);
        }
      };

      const sections = [
        { id: 'checker', title: `Checker Dates (${stats.checker})`, entries: buckets.checker, badgeCls: isDark ? 'bg-amber-500/20 text-amber-200 border-amber-500/40' : 'bg-amber-100 text-amber-900 border-amber-300' },
        { id: 'maker', title: `Maker Dates (${stats.maker})`, entries: buckets.maker, badgeCls: isDark ? 'bg-emerald-500/20 text-emerald-200 border-emerald-500/40' : 'bg-emerald-100 text-emerald-900 border-emerald-300' },
        { id: 'pl', title: `PL — Privilege Leave (${stats.pl})`, entries: buckets.pl, badgeCls: isDark ? 'bg-yellow-400/25 text-yellow-200 border-yellow-400/50' : 'bg-yellow-200 text-yellow-950 border-yellow-400' },
        { id: 'sl', title: `SL — Sick Leave (${stats.sl})`, entries: buckets.sl, badgeCls: isDark ? 'bg-red-500/25 text-red-200 border-red-500/45' : 'bg-red-100 text-red-800 border-red-300' },
        { id: 'wo', title: `WO — All Week Offs (${stats.wo})`, entries: buckets.wo, badgeCls: isDark ? 'bg-slate-700/70 text-slate-200 border-slate-600' : 'bg-slate-100 text-slate-700 border-slate-300' },
        { id: 'weekendWo', title: `Sat/Sun WO (${stats.weekendWo} · ${stats.satWo}S / ${stats.sunWo}U)`, entries: buckets.weekendWo, badgeCls: isDark ? 'bg-indigo-500/25 text-indigo-200 border-indigo-500/40' : 'bg-indigo-100 text-indigo-900 border-indigo-300' }
      ];

      const btnSec = isDark ? 'bg-slate-800 border-slate-700 text-slate-300 hover:bg-slate-700' : 'bg-white border-slate-300 text-slate-700 hover:bg-slate-50';

      return (
        <div className="space-y-4">
          <div className="flex flex-wrap items-start justify-between gap-3">
            <div className="flex items-center gap-3">
              <MemberAvatar name={agent.empName} seed={agKey} sizeCls="w-11 h-11 text-sm" />
              <div>
                <h3 className="text-base sm:text-lg font-extrabold">{agent.empName} — Individual Dates Only</h3>
                <p className={`text-xs ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>
                  {agent.empId} · {scope === 'year' ? `Full Year ${year}` : monthLabel}
                </p>
              </div>
            </div>
            <div className="flex flex-wrap items-center gap-1.5">
              <div className={`inline-flex p-0.5 rounded-xl border ${isDark ? 'bg-slate-950/60 border-slate-800' : 'bg-slate-100 border-slate-200'}`}>
                <button type="button" onClick={() => setScope('month')} className={`px-2.5 py-1 rounded-lg text-[11px] font-bold ${scope === 'month' ? 'bg-indigo-600 text-white' : ''}`}>{monthLabel.split(' ')[0]}</button>
                <button type="button" onClick={() => setScope('year')} className={`px-2.5 py-1 rounded-lg text-[11px] font-bold ${scope === 'year' ? 'bg-indigo-600 text-white' : ''}`}>Year {year}</button>
              </div>
              <button type="button" onClick={handleCopyDates} className="px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-extrabold transition">
                {copied ? 'Copied!' : 'Copy Dates'}
              </button>
            </div>
          </div>

          <div className="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-7 gap-2 text-center">
            {[
              { label: 'Maker', val: stats.maker, cls: isDark ? 'bg-emerald-500/15 border-emerald-500/30 text-emerald-300' : 'bg-emerald-50 border-emerald-200 text-emerald-800' },
              { label: 'Checker', val: stats.checker, cls: isDark ? 'bg-amber-500/15 border-amber-500/30 text-amber-300' : 'bg-amber-50 border-amber-200 text-amber-800' },
              { label: 'Total M+C', val: stats.mcTotal, cls: isDark ? 'bg-indigo-500/15 border-indigo-500/30 text-indigo-300' : 'bg-indigo-50 border-indigo-200 text-indigo-800' },
              { label: 'PL', val: stats.pl, cls: isDark ? 'bg-yellow-400/20 border-yellow-400/40 text-yellow-200' : 'bg-yellow-100 border-yellow-300 text-yellow-950' },
              { label: 'SL', val: stats.sl, cls: isDark ? 'bg-red-500/20 border-red-500/40 text-red-300' : 'bg-red-50 border-red-200 text-red-800' },
              { label: 'WO Total', val: stats.wo, cls: isDark ? 'bg-slate-800 border-slate-700 text-slate-200' : 'bg-slate-100 border-slate-200 text-slate-800' },
              { label: 'Sat/Sun WO', val: `${stats.weekendWo} (${stats.satWo}S/${stats.sunWo}U)`, cls: isDark ? 'bg-purple-500/15 border-purple-500/30 text-purple-300' : 'bg-purple-50 border-purple-200 text-purple-800' }
            ].map((k) => (
              <div key={k.label} className={`rounded-2xl border p-2.5 ${k.cls}`}>
                <div className="text-[10px] font-bold opacity-80">{k.label}</div>
                <div className="text-base sm:text-lg font-extrabold tabular-nums mt-0.5">{k.val}</div>
              </div>
            ))}
          </div>

          <div className="flex flex-wrap gap-1.5">
            {[{ id: 'all', label: 'All Buckets' }, ...sections.map((s) => ({ id: s.id, label: s.title }))].map((f) => (
              <button key={f.id} type="button" onClick={() => setFilter(f.id)} className={`px-2.5 py-1 rounded-full border text-[11px] font-bold ${filter === f.id ? 'bg-indigo-600 text-white border-indigo-600' : btnSec}`}>
                {f.label}
              </button>
            ))}
          </div>

          <div className="space-y-2.5">
            {sections.filter((s) => filter === 'all' || filter === s.id).map((sec) => (
              <div key={sec.id} className={`rounded-2xl border p-3.5 ${isDark ? 'bg-slate-950/50 border-slate-800' : 'bg-slate-50/70 border-slate-200'}`}>
                <div className="text-xs font-extrabold mb-2">{sec.title}</div>
                {sec.entries.length === 0 ? (
                  <div className="text-[11px] opacity-50">No dates recorded.</div>
                ) : (
                  <div className="flex flex-wrap gap-1.5">
                    {sec.entries.map((e) => (
                      <span key={e.iso} className={`px-2 py-0.5 rounded-lg border text-[11px] font-bold tabular-nums ${sec.badgeCls}`}>
                        {e.dmy} <span className="opacity-70">({e.dayShort})</span>
                      </span>
                    ))}
                  </div>
                )}
              </div>
            ))}
          </div>
        </div>
      );
    }

    function AllAgentsActivityPanel({ rosterAgents, cells, monthLabel, monthIsos, yearIsos, year, isDark, onClickAgentName }) {
      const [scope, setScope] = useState('month');
      const [search, setSearch] = useState('');
      const [catFilter, setCatFilter] = useState('all');
      const [hideZero, setHideZero] = useState(false);
      const [copiedKey, setCopiedKey] = useState('');

      const activeIsos = scope === 'year' ? yearIsos : monthIsos;
      const periodLabel = scope === 'year' ? `Full Year ${year}` : monthLabel;

      const rows = useMemo(() => {
        const q = search.trim().toLowerCase();
        return rosterAgents
          .filter((a) => !q || a.empName.toLowerCase().includes(q) || a.empId.toLowerCase().includes(q))
          .map((a) => {
            const k = getAgentKey(a);
            const stats = calcAgentStatsForDates(cells, k, activeIsos);
            const buckets = buildAgentDateBuckets(cells, k, activeIsos);
            return { agent: a, key: k, stats, buckets };
          })
          .filter((r) => {
            if (!hideZero || catFilter === 'all') return true;
            return (r.buckets[catFilter] || []).length > 0;
          });
      }, [rosterAgents, cells, activeIsos, search, catFilter, hideZero]);

      const grand = useMemo(() => sumStatsList(rows.map((r) => r.stats)), [rows]);

      const fmtList = (arr) => arr.length ? arr.map((e) => `${e.dmy} (${e.dayShort})`).join(', ') : 'None';

      const handleCopyOne = (r) => {
        const text = [
          `${r.agent.empName} (${r.agent.empId}) — ${periodLabel}`,
          `Maker (${r.stats.maker}): ${fmtList(r.buckets.maker)}`,
          `Checker (${r.stats.checker}): ${fmtList(r.buckets.checker)}`,
          `M+C (${r.stats.mcTotal}) | PL (${r.stats.pl}): ${fmtList(r.buckets.pl)} | SL (${r.stats.sl}): ${fmtList(r.buckets.sl)}`,
          `WO (${r.stats.wo}) | Sat/Sun WO (${r.stats.weekendWo} = ${r.stats.satWo}S/${r.stats.sunWo}U): ${fmtList(r.buckets.weekendWo)}`
        ].join('\n');
        if (copyTextSafe(text)) {
          setCopiedKey(r.key);
          setTimeout(() => setCopiedKey(''), 1600);
        }
      };

      const handleCopyAll = () => {
        const out = rows.map((r) => `${r.agent.empName} (${r.agent.empId}) | M:${r.stats.maker} C:${r.stats.checker} M+C:${r.stats.mcTotal} SL:${r.stats.sl} PL:${r.stats.pl} WO:${r.stats.wo} Sat/Sun:${r.stats.weekendWo}(${r.stats.satWo}S/${r.stats.sunWo}U)\n  SL: ${fmtList(r.buckets.sl)}\n  PL: ${fmtList(r.buckets.pl)}\n  Checker: ${fmtList(r.buckets.checker)}`).join('\n\n');
        if (copyTextSafe(`${periodLabel} — All Agents Activity\n\n${out}`)) {
          setCopiedKey('ALL');
          setTimeout(() => setCopiedKey(''), 1600);
        }
      };

      const inputCls = isDark ? 'bg-slate-800 border-slate-700 text-slate-100' : 'bg-white border-slate-300 text-slate-900';
      const btnSec = isDark ? 'bg-slate-800 border-slate-700 text-slate-300' : 'bg-white border-slate-300 text-slate-700';

      return (
        <div className="space-y-4">
          <div className="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 className="text-base sm:text-lg font-extrabold">All Agents Activity — {periodLabel}</h3>
              <p className={`text-xs ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>Totals &amp; exact dd/mm/yyyy dates for Maker, Checker, M+C, SL (red), PL (yellow), WO &amp; Sat/Sun WO.</p>
            </div>
            <div className="flex flex-wrap items-center gap-2">
              <div className={`inline-flex p-0.5 rounded-xl border ${isDark ? 'bg-slate-950/60 border-slate-800' : 'bg-slate-100 border-slate-200'}`}>
                <button type="button" onClick={() => setScope('month')} className={`px-2.5 py-1 rounded-lg text-[11px] font-bold ${scope === 'month' ? 'bg-indigo-600 text-white' : ''}`}>{monthLabel.split(' ')[0]}</button>
                <button type="button" onClick={() => setScope('year')} className={`px-2.5 py-1 rounded-lg text-[11px] font-bold ${scope === 'year' ? 'bg-indigo-600 text-white' : ''}`}>Year {year}</button>
              </div>
              <button type="button" onClick={handleCopyAll} className="px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-extrabold">
                {copiedKey === 'ALL' ? 'Copied All!' : 'Copy All'}
              </button>
            </div>
          </div>

          <div className="flex flex-wrap items-center gap-2 text-xs">
            <input type="search" value={search} onChange={(e) => setSearch(e.target.value)} placeholder="Search agent or Emp ID…" className={`px-3 py-2 rounded-xl border flex-1 min-w-[180px] ${inputCls}`} />
            <label className="inline-flex items-center gap-1.5 font-semibold cursor-pointer">
              <input type="checkbox" checked={hideZero} onChange={(e) => setHideZero(e.target.checked)} />
              <span>Hide 0 matches</span>
            </label>
          </div>

          <div className="flex flex-wrap gap-1.5">
            {[
              { id: 'all', label: 'All Types', act: 'bg-indigo-600 text-white border-indigo-600' },
              { id: 'maker', label: 'Maker', act: 'bg-emerald-600 text-white border-emerald-600' },
              { id: 'checker', label: 'Checker', act: 'bg-amber-500 text-white border-amber-500' },
              { id: 'sl', label: 'SL (Red)', act: 'bg-red-600 text-white border-red-600' },
              { id: 'pl', label: 'PL (Yellow)', act: 'bg-yellow-400 text-yellow-950 border-yellow-500' },
              { id: 'wo', label: 'WO', act: 'bg-slate-700 text-white border-slate-700' },
              { id: 'weekendWo', label: 'Sat/Sun WO', act: 'bg-purple-600 text-white border-purple-600' }
            ].map((f) => (
              <button key={f.id} type="button" onClick={() => setCatFilter(f.id)} className={`px-2.5 py-1 rounded-full border text-[11px] font-bold ${catFilter === f.id ? f.act : btnSec}`}>
                {f.label}
              </button>
            ))}
          </div>

          <div className={`rounded-2xl border p-3 flex flex-wrap gap-3 text-xs font-extrabold ${isDark ? 'bg-indigo-500/10 border-indigo-500/30' : 'bg-indigo-50 border-indigo-200'}`}>
            <span>Team Grand Totals ({rows.length}):</span>
            <span className="text-emerald-600 dark:text-emerald-300">Maker {grand.maker}</span>
            <span className="text-amber-600 dark:text-amber-300">Checker {grand.checker}</span>
            <span className="text-indigo-600 dark:text-indigo-300">M+C {grand.mcTotal}</span>
            <span className="text-red-600 dark:text-red-300">SL {grand.sl}</span>
            <span className="text-yellow-700 dark:text-yellow-300">PL {grand.pl}</span>
            <span>WO {grand.wo}</span>
            <span className="text-purple-600 dark:text-purple-300">Sat/Sun WO {grand.weekendWo} ({grand.satWo}S/{grand.sunWo}U)</span>
          </div>

          <div className="space-y-3">
            {rows.map((r) => (
              <div key={r.key} className={`rounded-2xl border p-4 space-y-2.5 ${isDark ? 'bg-slate-950/45 border-slate-800' : 'bg-white border-slate-200'}`}>
                <div className="flex flex-wrap items-center justify-between gap-2">
                  <button type="button" onClick={() => onClickAgentName && onClickAgentName(r.agent)} className="flex items-center gap-2.5 text-left hover:text-indigo-500 transition">
                    <MemberAvatar name={r.agent.empName} seed={r.key} sizeCls="w-8 h-8 text-[10px]" />
                    <div>
                      <div className="text-sm font-extrabold">{r.agent.empName}</div>
                      <div className="text-[10px] opacity-60">{r.agent.empId}</div>
                    </div>
                  </button>
                  <div className="flex flex-wrap items-center gap-2 text-[11px] font-extrabold">
                    <span className="text-emerald-600 dark:text-emerald-300">M: {r.stats.maker}</span>
                    <span className="text-amber-600 dark:text-amber-300">C: {r.stats.checker}</span>
                    <span className="text-indigo-600 dark:text-indigo-300">M+C: {r.stats.mcTotal}</span>
                    <span className="text-red-600 dark:text-red-300">SL: {r.stats.sl}</span>
                    <span className="text-yellow-700 dark:text-yellow-300">PL: {r.stats.pl}</span>
                    <span className="opacity-75">WO: {r.stats.wo}</span>
                    <span className="text-purple-600 dark:text-purple-300">Sat/Sun: {r.stats.weekendWo} ({r.stats.satWo}S/{r.stats.sunWo}U)</span>
                    <button type="button" onClick={() => handleCopyOne(r)} className={`px-2 py-0.5 rounded-lg border text-[10px] font-bold ${btnSec}`}>
                      {copiedKey === r.key ? 'Copied' : 'Copy'}
                    </button>
                  </div>
                </div>

                <div className="space-y-1.5 text-[11px]">
                  {[
                    { id: 'maker', label: 'Maker', items: r.buckets.maker, cls: isDark ? 'bg-emerald-500/20 text-emerald-200 border-emerald-500/35' : 'bg-emerald-100 text-emerald-900 border-emerald-300' },
                    { id: 'checker', label: 'Checker', items: r.buckets.checker, cls: isDark ? 'bg-amber-500/20 text-amber-200 border-amber-500/35' : 'bg-amber-100 text-amber-900 border-amber-300' },
                    { id: 'sl', label: 'SL', items: r.buckets.sl, cls: isDark ? 'bg-red-500/25 text-red-200 border-red-500/45' : 'bg-red-100 text-red-800 border-red-300' },
                    { id: 'pl', label: 'PL', items: r.buckets.pl, cls: isDark ? 'bg-yellow-400/25 text-yellow-200 border-yellow-400/45' : 'bg-yellow-200 text-yellow-950 border-yellow-400' },
                    { id: 'wo', label: 'WO', items: r.buckets.wo, cls: isDark ? 'bg-slate-700/70 text-slate-200 border-slate-600' : 'bg-slate-100 text-slate-700 border-slate-300' },
                    { id: 'weekendWo', label: 'Sat/Sun WO', items: r.buckets.weekendWo, cls: isDark ? 'bg-purple-500/20 text-purple-200 border-purple-500/35' : 'bg-purple-100 text-purple-900 border-purple-300' }
                  ]
                    .filter((b) => catFilter === 'all' ? b.items.length > 0 : b.id === catFilter)
                    .map((b) => (
                      <div key={b.id} className="flex flex-wrap items-center gap-1">
                        <span className="font-extrabold w-20 shrink-0 opacity-75">{b.label} ({b.items.length}):</span>
                        {b.items.length === 0 ? (
                          <span className="opacity-45">None</span>
                        ) : (
                          b.items.map((it) => (
                            <span key={it.iso} className={`px-1.5 py-0.5 rounded border font-bold tabular-nums text-[10px] ${b.cls}`}>
                              {it.dmy}
                            </span>
                          ))
                        )}
                      </div>
                    ))}
                </div>
              </div>
            ))}
          </div>
        </div>
      );
    }

    /* =========================================================================
       8. MAIN APPLICATION COMPONENT
       ========================================================================= */
    function App() {
      // Theme & Accessibility Scale
      const [isDark, setIsDark] = useState(() => {
        try {
          const saved = localStorage.getItem(STORAGE_KEYS.THEME);
          if (saved === 'dark') return true;
          if (saved === 'light') return false;
          return false;
        } catch (e) { return false; }
      });
      const [textLg, setTextLg] = useState(() => {
        try { return localStorage.getItem(STORAGE_KEYS.TEXT_LG) === 'on'; } catch (e) { return false; }
      });

      useEffect(() => {
        document.documentElement.classList.toggle('dark', isDark);
        try { localStorage.setItem(STORAGE_KEYS.THEME, isDark ? 'dark' : 'light'); } catch (e) {}
      }, [isDark]);

      useEffect(() => {
        document.documentElement.classList.toggle('text-scale-lg', textLg);
        try { localStorage.setItem(STORAGE_KEYS.TEXT_LG, textLg ? 'on' : 'off'); } catch (e) {}
      }, [textLg]);

      // Live IST Clock
      const [istNow, setIstNow] = useState(() => getIstDateParts(new Date()));
      const lastKnownIsoRef = useRef(istNow.iso);
      const onDateRolloverRef = useRef(null);

      // Core Persistent Data
      const [agents, setAgents] = useState(() => {
        try {
          const saved = safeParseJson(localStorage.getItem(STORAGE_KEYS.AGENTS), null);
          return normalizeLoadedAgents(saved);
        } catch (e) {
          return buildDefaultAgents();
        }
      });

      const [cells, setCells] = useState(() => {
        try {
          const loadedAgents = normalizeLoadedAgents(safeParseJson(localStorage.getItem(STORAGE_KEYS.AGENTS), null));
          const savedCells = safeParseJson(localStorage.getItem(STORAGE_KEYS.CELLS), null);
          if (savedCells && typeof savedCells === 'object' && Object.keys(savedCells).length > 0) {
            if (!localStorage.getItem(STORAGE_KEYS.TOPPED_UP)) {
              const topped = topUpMissingSchedule(savedCells, loadedAgents);
              try { localStorage.setItem(STORAGE_KEYS.TOPPED_UP, '1'); } catch (e) {}
              return topped;
            }
            return savedCells;
          }
          try { localStorage.setItem(STORAGE_KEYS.TOPPED_UP, '1'); } catch (e) {}
          return buildDefaultCells(loadedAgents);
        } catch (e) {
          return buildDefaultCells(buildDefaultAgents());
        }
      });

      const [requests, setRequests] = useState(() => {
        try {
          const saved = safeParseJson(localStorage.getItem(STORAGE_KEYS.REQUESTS), null);
          if (Array.isArray(saved)) return saved;
        } catch (e) {}
        return buildDefaultRequests();
      });

      const [sharedPasscode, setSharedPasscode] = useState(() => {
        try { return localStorage.getItem(STORAGE_KEYS.PASSCODE) || DEFAULT_SHARED_PASSCODE; } catch (e) { return DEFAULT_SHARED_PASSCODE; }
      });

      const [logoData, setLogoData] = useState(() => {
        try { return localStorage.getItem(STORAGE_KEYS.LOGO) || ''; } catch (e) { return ''; }
      });

      // Holiday Calendar (Mandatory MH & Optional OH)
      const [holidays, setHolidays] = useState(() => {
        try {
          const saved = safeParseJson(localStorage.getItem(STORAGE_KEYS.HOLIDAYS), null);
          if (Array.isArray(saved) && saved.length > 0) return normalizeHolidaysList(saved);
        } catch (e) {}
        return buildDefaultHolidays();
      });

      const holidaysMap = useMemo(() => {
        const m = {};
        holidays.forEach((h) => { m[h.iso] = h; });
        return m;
      }, [holidays]);

      // Persist core datasets
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.AGENTS, JSON.stringify(agents)); } catch (e) {} }, [agents]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.CELLS, JSON.stringify(cells)); } catch (e) {} }, [cells]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.REQUESTS, JSON.stringify(requests)); } catch (e) {} }, [requests]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.PASSCODE, sharedPasscode); } catch (e) {} }, [sharedPasscode]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.LOGO, logoData); } catch (e) {} }, [logoData]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.HOLIDAYS, JSON.stringify(holidays)); } catch (e) {} }, [holidays]);

      // Filtered Agent Lists (Off-Roster Admins like Abhishek are strictly excluded from roster-facing lists)
      const adminAgents = useMemo(() => agents.filter((a) => a && a.isAdmin), [agents]);
      const rosterAgents = useMemo(() => agents.filter((a) => a && a.inRoster !== false), [agents]);

      // Persistent Login Sessions
      const [agentSessionEmail, setAgentSessionEmail] = useState(() => {
        try { return normalizeEmail(localStorage.getItem(STORAGE_KEYS.AGENT_SESSION_EMAIL) || ''); } catch (e) { return ''; }
      });
      const [adminSessionKey, setAdminSessionKey] = useState(() => {
        try { return String(localStorage.getItem(STORAGE_KEYS.ADMIN_SESSION_KEY) || '').toUpperCase(); } catch (e) { return ''; }
      });

      const loggedInAdmin = useMemo(() => {
        if (!adminSessionKey) return null;
        return adminAgents.find((a) => getAgentKey(a) === adminSessionKey) || null;
      }, [adminSessionKey, adminAgents]);

      const loggedInAgent = useMemo(() => {
        if (!agentSessionEmail) return null;
        return rosterAgents.find((a) => emailsMatchLoosely(a.email, agentSessionEmail)) || null;
      }, [agentSessionEmail, rosterAgents]);

      const isAdminUnlocked = Boolean(loggedInAdmin);

      useEffect(() => {
        if (agentSessionEmail && !loggedInAgent) {
          setAgentSessionEmail('');
          try { localStorage.removeItem(STORAGE_KEYS.AGENT_SESSION_EMAIL); } catch (e) {}
        }
      }, [agentSessionEmail, loggedInAgent]);

      useEffect(() => {
        if (adminSessionKey && !loggedInAdmin) {
          setAdminSessionKey('');
          try { localStorage.removeItem(STORAGE_KEYS.ADMIN_SESSION_KEY); } catch (e) {}
        }
      }, [adminSessionKey, loggedInAdmin]);

      const appView = isAdminUnlocked ? 'ADMIN' : (loggedInAgent ? 'AGENT' : 'HOME');

      // Navigation & Date Selection States
      const [activeTab, setActiveTab] = useState('Today');
      const [agentSubTab, setAgentSubTab] = useState('schedule');
      const [agentScheduleFilter, setAgentScheduleFilter] = useState('all');
      const [agentScheduleView, setAgentScheduleView] = useState('grid');
      const [teamStatsView, setTeamStatsView] = useState('summary');
      const [dailyView, setDailyView] = useState('table');
      const [rosterViewMode, setRosterViewMode] = useState('week');

      const [selectedMonthIso, setSelectedMonthIso] = useState(() => istNow.iso.slice(0, 7));
      const [overviewMode, setOverviewMode] = useState('week');
      const [overviewWeekStartIso, setOverviewWeekStartIso] = useState(() => getMondayIso(istNow.iso));
      const [overviewMonthIso, setOverviewMonthIso] = useState(() => istNow.iso.slice(0, 7));
      const [briefingDateIso, setBriefingDateIso] = useState(() => istNow.iso);
      const [rosterWeekStartIso, setRosterWeekStartIso] = useState(() => getMondayIso(istNow.iso));

      // Home Login Form & Daily Roster Breakdown Date
      const [emailInput, setEmailInput] = useState('');
      const [emailError, setEmailError] = useState('');
      const [homeDailyIso, setHomeDailyIso] = useState(() => istNow.iso);

      // Google Sheet Sync & Hidden Permanent 12:00 AM IST Auto-Update
      const [sheetUrl, setSheetUrl] = useState(() => {
        try {
          const params = new URLSearchParams(window.location.search || '');
          const fromUrl = String(params.get('sheet') || '').trim();
          if (fromUrl && /^https?:\/\//i.test(fromUrl)) {
            localStorage.setItem(STORAGE_KEYS.SHEET_URL, fromUrl);
            return fromUrl;
          }
          return localStorage.getItem(STORAGE_KEYS.SHEET_URL) || '';
        } catch (e) { return ''; }
      });
      const [autoSync, setAutoSync] = useState(() => {
        try { return localStorage.getItem(STORAGE_KEYS.AUTO_SYNC) === 'on'; } catch (e) { return false; }
      });
      const midnightAutoSync = true;
      const [lastSyncStr, setLastSyncStr] = useState(() => {
        try { return localStorage.getItem(STORAGE_KEYS.LAST_SYNC) || 'Ready'; } catch (e) { return 'Ready'; }
      });
      const [lastMidnightSyncStr, setLastMidnightSyncStr] = useState(() => {
        try { return localStorage.getItem(STORAGE_KEYS.LAST_MIDNIGHT_SYNC) || ''; } catch (e) { return ''; }
      });
      const [isSyncing, setIsSyncing] = useState(false);
      const lastMidnightRunIsoRef = useRef('');

      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.SHEET_URL, sheetUrl); } catch (e) {} }, [sheetUrl]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.AUTO_SYNC, autoSync ? 'on' : 'off'); } catch (e) {} }, [autoSync]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.MIDNIGHT_AUTO_SYNC, 'on'); } catch (e) {} }, []);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.LAST_SYNC, lastSyncStr); } catch (e) {} }, [lastSyncStr]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.LAST_MIDNIGHT_SYNC, lastMidnightSyncStr); } catch (e) {} }, [lastMidnightSyncStr]);

      // Undo Stack & Toast Feedback
      const [undoStack, setUndoStack] = useState([]);
      const [toastMsg, setToastMsg] = useState('');
      const toastTimerRef = useRef(null);

      const showToast = useCallback((msg) => {
        setToastMsg(String(msg || ''));
        if (toastTimerRef.current) clearTimeout(toastTimerRef.current);
        toastTimerRef.current = setTimeout(() => setToastMsg(''), 3400);
      }, []);

      useEffect(() => {
        if (BOOT_SYNC_INFO.appliedSnapshot) {
          showToast(`Loaded latest published roster (${BOOT_SYNC_INFO.publishedAt || 'Updated'}).`);
        } else if (BOOT_SYNC_INFO.forcedReset) {
          showToast('Browser cache cleared — loaded latest team roster.');
        }
      }, [showToast]);

      const pushUndo = useCallback((label) => {
        setUndoStack((prev) => [{ label, snapshot: JSON.parse(JSON.stringify(cells)) }, ...prev].slice(0, 12));
      }, [cells]);

      const handleUndo = useCallback(() => {
        setUndoStack((prev) => {
          if (!prev.length) return prev;
          const [top, ...rest] = prev;
          setCells(top.snapshot);
          showToast(`Undid: ${top.label}`);
          return rest;
        });
      }, [showToast]);

      // Auto-Plan & Draft 1-4 States
      const [planScope, setPlanScope] = useState('2');
      const [planStartIso, setPlanStartIso] = useState(() => addDaysIso(getMondayIso(istNow.iso), 7));
      const [planMonthIso, setPlanMonthIso] = useState(() => {
        const y = istNow.year;
        const m = istNow.month;
        return m === 12 ? `${y + 1}-01` : `${y}-${pad2(m + 1)}`;
      });
      const [planMinCheckers, setPlanMinCheckers] = useState(2);
      const [planMinHc, setPlanMinHc] = useState(() => {
        try {
          const v = Number(localStorage.getItem(STORAGE_KEYS.PLAN_MIN_HC));
          return [3, 4, 5, 6].includes(v) ? v : 5;
        } catch (e) { return 5; }
      });
      const [planSplitMode, setPlanSplitMode] = useState(() => {
        try { return localStorage.getItem(STORAGE_KEYS.PLAN_SPLIT_MODE) === 'FIXED' ? 'FIXED' : 'HC_RULE'; } catch (e) { return 'HC_RULE'; }
      });
      const [planHcSplitRules, setPlanHcSplitRules] = useState(() => {
        try {
          const raw = safeParseJson(localStorage.getItem(STORAGE_KEYS.PLAN_HC_SPLIT_RULES), null);
          return sanitizeHcSplitRules(raw || DEFAULT_HC_SPLIT_RULES, 8);
        } catch (e) { return sanitizeHcSplitRules(DEFAULT_HC_SPLIT_RULES, 8); }
      });
      const [planWoPattern, setPlanWoPattern] = useState(() => {
        try { return localStorage.getItem(STORAGE_KEYS.PLAN_WO_PATTERN) === 'BALANCED' ? 'BALANCED' : 'CONSECUTIVE'; } catch (e) { return 'CONSECUTIVE'; }
      });

      const [wkndAutoCapture, setWkndAutoCapture] = useState(() => {
        try { return localStorage.getItem(STORAGE_KEYS.PLAN_WKND_AUTO_CAPTURE) !== 'off'; } catch (e) { return true; }
      });
      const [wkndMinHc, setWkndMinHc] = useState(() => {
        try {
          const v = Number(localStorage.getItem(STORAGE_KEYS.PLAN_WKND_MIN_HC));
          return [2, 3, 4].includes(v) ? v : 3;
        } catch (e) { return 3; }
      });
      const [wkndMaxHc, setWkndMaxHc] = useState(() => {
        try {
          const v = Number(localStorage.getItem(STORAGE_KEYS.PLAN_WKND_MAX_HC));
          return [3, 4, 5].includes(v) ? v : 4;
        } catch (e) { return 4; }
      });
      const [autoCaptureScope, setAutoCaptureScope] = useState(() => {
        try {
          const v = localStorage.getItem(STORAGE_KEYS.PLAN_AUTO_CAPTURE_SCOPE);
          return ['WEEKEND', 'WEEKDAY', 'ALL'].includes(v) ? v : 'WEEKEND';
        } catch (e) { return 'WEEKEND'; }
      });

      const [holidayMode, setHolidayMode] = useState(() => {
        try {
          const v = localStorage.getItem(STORAGE_KEYS.PLAN_HOLIDAY_MODE);
          return ['STAFF_MIN', 'ALL_HOLIDAY', 'IGNORE'].includes(v) ? v : 'STAFF_MIN';
        } catch (e) { return 'STAFF_MIN'; }
      });
      const [holidayMinHc, setHolidayMinHc] = useState(() => {
        try {
          const v = Number(localStorage.getItem(STORAGE_KEYS.PLAN_HOLIDAY_MIN_HC));
          return [1, 2, 3, 4, 5, 6].includes(v) ? v : 3;
        } catch (e) { return 3; }
      });
      const [showHcRulesDrawer, setShowHcRulesDrawer] = useState(false);

      const [savedDrafts, setSavedDrafts] = useState(() => {
        try {
          const arr = safeParseJson(localStorage.getItem(STORAGE_KEYS.ROSTER_DRAFTS), []);
          return Array.isArray(arr) ? arr : [];
        } catch (e) { return []; }
      });
      const [selectedDraftId, setSelectedDraftId] = useState(() => {
        try { return localStorage.getItem(STORAGE_KEYS.SELECTED_DRAFT_ID) || ''; } catch (e) { return ''; }
      });
      const [appliedDraftId, setAppliedDraftId] = useState(() => {
        try { return localStorage.getItem(STORAGE_KEYS.APPLIED_DRAFT_ID) || ''; } catch (e) { return ''; }
      });

      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.PLAN_MIN_HC, String(planMinHc)); } catch (e) {} }, [planMinHc]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.PLAN_SPLIT_MODE, planSplitMode); } catch (e) {} }, [planSplitMode]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.PLAN_HC_SPLIT_RULES, JSON.stringify(planHcSplitRules)); } catch (e) {} }, [planHcSplitRules]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.PLAN_WO_PATTERN, planWoPattern); } catch (e) {} }, [planWoPattern]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.PLAN_WKND_AUTO_CAPTURE, wkndAutoCapture ? 'on' : 'off'); } catch (e) {} }, [wkndAutoCapture]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.PLAN_WKND_MIN_HC, String(wkndMinHc)); } catch (e) {} }, [wkndMinHc]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.PLAN_WKND_MAX_HC, String(Math.max(wkndMinHc, wkndMaxHc))); } catch (e) {} }, [wkndMinHc, wkndMaxHc]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.PLAN_AUTO_CAPTURE_SCOPE, autoCaptureScope); } catch (e) {} }, [autoCaptureScope]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.PLAN_HOLIDAY_MODE, holidayMode); } catch (e) {} }, [holidayMode]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.PLAN_HOLIDAY_MIN_HC, String(holidayMinHc)); } catch (e) {} }, [holidayMinHc]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.ROSTER_DRAFTS, JSON.stringify(savedDrafts)); } catch (e) {} }, [savedDrafts]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.SELECTED_DRAFT_ID, selectedDraftId); } catch (e) {} }, [selectedDraftId]);
      useEffect(() => { try { localStorage.setItem(STORAGE_KEYS.APPLIED_DRAFT_ID, appliedDraftId); } catch (e) {} }, [appliedDraftId]);

      // Holiday Manager States
      const [holidayYear, setHolidayYear] = useState(() => Number(String(istNow.iso).slice(0, 4)) || 2026);
      const [holidayFilter, setHolidayFilter] = useState('ALL');
      const [isFetchingHolidays, setIsFetchingHolidays] = useState(false);
      const [showIcsImport, setShowIcsImport] = useState(false);
      const [icsUrlInput, setIcsUrlInput] = useState('');
      const [customHolDate, setCustomHolDate] = useState(istNow.iso);
      const [customHolName, setCustomHolName] = useState('');
      const [customHolType, setCustomHolType] = useState('OH');
      const [activeHolidayModal, setActiveHolidayModal] = useState(null);
      const [holDraftAssignments, setHolDraftAssignments] = useState({});
      const [holAutoStaffHc, setHolAutoStaffHc] = useState(3);

      // Modals & Menus
      const [showMoreMenu, setShowMoreMenu] = useState(false);
      const [showUnlockModal, setShowUnlockModal] = useState(false);
      const [unlockAdminKey, setUnlockAdminKey] = useState('');
      const [unlockPassInput, setUnlockPassInput] = useState('');
      const [unlockShowPass, setUnlockShowPass] = useState(false);
      const [unlockError, setUnlockError] = useState('');

      const [showPasscodeModal, setShowPasscodeModal] = useState(false);
      const [newPassInput, setNewPassInput] = useState('');
      const [showNewPass, setShowNewPass] = useState(false);

      const [showMembersModal, setShowMembersModal] = useState(false);
      const [newMemId, setNewMemId] = useState('');
      const [newMemName, setNewMemName] = useState('');
      const [newMemEmail, setNewMemEmail] = useState('');
      const [newMemIsAdmin, setNewMemIsAdmin] = useState(false);
      const [newMemInRoster, setNewMemInRoster] = useState(true);

      const [showDataModal, setShowDataModal] = useState(false);
      const [dataModalTab, setDataModalTab] = useState('bulk');
      const [bulkFromIso, setBulkFromIso] = useState(istNow.iso);
      const [bulkToIso, setBulkToIso] = useState(addDaysIso(istNow.iso, 6));
      const [bulkDayFilter, setBulkDayFilter] = useState('ALL');
      const [bulkShiftCode, setBulkShiftCode] = useState('M');
      const [bulkOnlyEmpty, setBulkOnlyEmpty] = useState(false);
      const [bulkSelectedKeys, setBulkSelectedKeys] = useState([]);
      const [pasteRawText, setPasteRawText] = useState('');
      const [pasteDateOrder, setPasteDateOrder] = useState('AUTO');
      const [pasteExactMatch, setPasteExactMatch] = useState(true);
      const hasUrlSheetParamRef = useRef((() => {
        try {
          const p = new URLSearchParams(window.location.search || '');
          const s = String(p.get('sheet') || '').trim();
          return Boolean(s && /^https?:\/\//i.test(s));
        } catch (e) { return false; }
      })());
      const [logoModalOpen, setLogoModalOpen] = useState(false);
      const [logoUrlDraft, setLogoUrlDraft] = useState('');
      const [showRequestModal, setShowRequestModal] = useState(false);
      const [reqType, setReqType] = useState('SL');
      const [reqFromIso, setReqFromIso] = useState(istNow.iso);
      const [reqToIso, setReqToIso] = useState(istNow.iso);
      const [reqSwapWithKey, setReqSwapWithKey] = useState('');
      const [reqReason, setReqReason] = useState('');
      const [reqFilter, setReqFilter] = useState('ALL');

      const [activeDateAgent, setActiveDateAgent] = useState(null);
      const [confirmCacheReset, setConfirmCacheReset] = useState(false);
      const [showPublishModal, setShowPublishModal] = useState(false);
      const [isPublishing, setIsPublishing] = useState(false);
      const [publishError, setPublishError] = useState('');
      const [publishCopied, setPublishCopied] = useState(false);
      const [syncBannerDismissed, setSyncBannerDismissed] = useState(false);

      const fileInputRef = useRef(null);
      const logoInputRef = useRef(null);
      const icsInputRef = useRef(null);

      useEffect(() => {
        if (showUnlockModal) {
          setUnlockError('');
          if (!adminAgents.some((a) => getAgentKey(a) === unlockAdminKey)) {
            setUnlockAdminKey(adminAgents.length ? getAgentKey(adminAgents[0]) : '');
          }
        }
      }, [showUnlockModal, adminAgents, unlockAdminKey]);

      useEffect(() => {
        const onKey = (e) => {
          if (e.key === 'Escape') {
            setShowMoreMenu(false);
            setShowUnlockModal(false);
            setShowPasscodeModal(false);
            setShowMembersModal(false);
            setShowDataModal(false);
            setLogoModalOpen(false);
            setShowRequestModal(false);
            setActiveDateAgent(null);
            setActiveHolidayModal(null);
            setShowPublishModal(false);
            setConfirmCacheReset(false);
          }
        };
        window.addEventListener('keydown', onKey);
        return () => window.removeEventListener('keydown', onKey);
      }, []);

      // Derived Month / Year Date Lists
      const selectedYear = useMemo(() => {
        const y = Number(String(selectedMonthIso || '').slice(0, 4));
        return Number.isFinite(y) && y >= 2020 ? y : 2026;
      }, [selectedMonthIso]);

      const selectedMonthLabel = useMemo(() => formatMonthLabel(selectedMonthIso), [selectedMonthIso]);
      const selectedMonthIsos = useMemo(() => getMonthIsos(selectedMonthIso), [selectedMonthIso]);
      const selectedMonthWeeks = useMemo(() => getMonthWeeks(selectedMonthIso), [selectedMonthIso]);
      const selectedYearAllIsos = useMemo(() => getYearIsos(selectedYear), [selectedYear]);

      // Today's Briefing & Overview Summary
      const briefingStats = useMemo(() => calcDayStats(cells, rosterAgents, briefingDateIso), [cells, rosterAgents, briefingDateIso]);

      const homeDailyGroups = useMemo(() => {
        const groups = { maker: [], checker: [], sl: [], pl: [], wo: [], oh: [], mh: [], tr: [], hd: [] };
        rosterAgents.forEach((ag) => {
          const k = getAgentKey(ag);
          const code = String((cells && cells[k] && cells[k][homeDailyIso]) || '').toUpperCase();
          if (code === 'M' || code === 'P') groups.maker.push(ag);
          else if (code === 'C') groups.checker.push(ag);
          else if (code === 'SL') groups.sl.push(ag);
          else if (code === 'PL') groups.pl.push(ag);
          else if (code === 'WO') groups.wo.push(ag);
          else if (code === 'OH') groups.oh.push(ag);
          else if (code === 'MH') groups.mh.push(ag);
          else if (code === 'TR') groups.tr.push(ag);
          else if (code === 'HD') groups.hd.push(ag);
        });
        return groups;
      }, [cells, rosterAgents, homeDailyIso]);

      const overviewDateIsos = useMemo(() => {
        if (overviewMode === 'month') return getMonthIsos(overviewMonthIso);
        return Array.from({ length: 7 }, (_, i) => addDaysIso(overviewWeekStartIso, i));
      }, [overviewMode, overviewMonthIso, overviewWeekStartIso]);

      const overviewDayRows = useMemo(() => overviewDateIsos.map((iso) => ({
        iso,
        dt: parseIsoUtc(iso),
        stats: calcDayStats(cells, rosterAgents, iso)
      })), [overviewDateIsos, cells, rosterAgents]);

      const overviewTotals = useMemo(() => sumStatsList(overviewDayRows.map((r) => r.stats)), [overviewDayRows]);

      const rosterWeekCountsMap = useMemo(() => {
        const m = {};
        for (let i = 0; i < 7; i++) {
          const iso = addDaysIso(rosterWeekStartIso, i);
          m[iso] = calcDayStats(cells, rosterAgents, iso);
        }
        return m;
      }, [rosterWeekStartIso, cells, rosterAgents]);

      const pastePreview = useMemo(() => {
        if (!pasteRawText.trim()) return null;
        try {
          return parseSpreadsheetText(pasteRawText, agents, pasteDateOrder, selectedYear);
        } catch (err) {
          return {
            format: 'Error',
            matchedCells: 0,
            clearedCells: 0,
            updates: {},
            clears: {},
            emails: {},
            dates: [],
            matchedAgents: [],
            skippedOffRoster: [],
            unmatchedAgents: [],
            unrecognizedCodes: [],
            unparsedHeaders: [],
            duplicateDates: [],
            detectedDateOrder: 'DMY',
            warnings: [`Could not parse pasted text: ${err && err.message ? err.message : 'Invalid format'}`]
          };
        }
      }, [pasteRawText, agents, pasteDateOrder, selectedYear]);

      const resolvePlanDateBounds = useCallback(() => {
        if (planScope === 'MONTH') {
          const isos = getMonthIsos(planMonthIso);
          return {
            startIso: isos[0],
            endIso: isos[isos.length - 1],
            scopeKey: `MONTH-${planMonthIso}`,
            scopeLabel: formatMonthLabel(planMonthIso)
          };
        }
        const wks = Number(planScope) || 2;
        const mon = getMondayIso(planStartIso || istNow.iso);
        const end = addDaysIso(mon, wks * 7 - 1);
        return {
          startIso: mon,
          endIso: end,
          scopeKey: `WKS-${wks}-${mon}`,
          scopeLabel: `${wks} Week${wks === 1 ? '' : 's'} (${formatIsoToShortDmy(mon)} – ${formatIsoToShortDmy(end)})`
        };
      }, [planScope, planMonthIso, planStartIso, istNow.iso]);

      const selectedDraft = useMemo(() => {
        if (!savedDrafts.length) return null;
        return savedDrafts.find((d) => d.id === selectedDraftId) || savedDrafts[0];
      }, [savedDrafts, selectedDraftId]);

      const selectedDraftAnalytics = useMemo(() => {
        if (!selectedDraft) return null;
        return computeDraftAnalytics(selectedDraft, rosterAgents, planMinHc);
      }, [selectedDraft, rosterAgents, planMinHc]);

      const maxAgentsNote = useMemo(() => {
        const n = rosterAgents.length;
        if (planMinHc * 7 > n * 5) {
          const needed = Math.ceil((planMinHc * 7) / 5);
          return `Note: With ${n} roster agents working 5 days/week (${n * 5} total shifts), holding Min ${planMinHc} HC on all 7 days requires ${planMinHc * 7} shifts (~${needed} agents). Auto-Plan will spread Week Offs as evenly as possible.`;
        }
        return '';
      }, [rosterAgents.length, planMinHc]);

      // Apply Spreadsheet Text
      const handleApplySpreadsheetText = useCallback((rawText, dateOrderPref = 'AUTO', sourceLabel = 'Google Sheet', opts = {}) => {
        const silent = Boolean(opts && opts.silent);
        const exactClear = opts && opts.exactMatch !== undefined ? Boolean(opts.exactMatch) : false;
        const parsed = parseSpreadsheetText(rawText, agents, dateOrderPref, selectedYear);
        const hasClears = exactClear && parsed.clearedCells > 0;
        if (parsed.matchedCells === 0 && !hasClears) {
          if (!silent) {
            const hint = parsed.warnings[0]
              || (parsed.unrecognizedCodes.length ? `Unrecognized codes: ${parsed.unrecognizedCodes.join(', ')}` : '0 valid shifts matched.');
            showToast(`Import skipped — ${hint}`);
          }
          return false;
        }
        if (!silent) pushUndo(`Import from ${sourceLabel}`);
        setCells((prev) => {
          const next = JSON.parse(JSON.stringify(prev));
          if (exactClear && parsed.clears) {
            Object.entries(parsed.clears).forEach(([k, isoList]) => {
              if (!next[k]) return;
              isoList.forEach((iso) => { delete next[k][iso]; });
            });
          }
          Object.entries(parsed.updates).forEach(([k, isoMap]) => {
            if (!next[k]) next[k] = {};
            Object.entries(isoMap).forEach(([iso, code]) => { next[k][iso] = code; });
          });
          return next;
        });
        if (parsed.emails && Object.keys(parsed.emails).length > 0) {
          setAgents((prev) => prev.map((a) => {
            const k = getAgentKey(a);
            const foundEmail = parsed.emails[k];
            return (foundEmail && !a.email) ? { ...a, email: foundEmail } : a;
          }));
        }
        if (sourceLabel === 'Pasted Sheet') setAutoSync(false);
        const now = getIstDateParts(new Date());
        setLastSyncStr(`${sourceLabel} · ${now.timeStr.slice(0, 5)} IST`);
        const firstIso = parsed.dates[0];
        const lastIso = parsed.dates[parsed.dates.length - 1];
        if (firstIso && !silent) {
          const coversToday = now.iso >= firstIso && now.iso <= lastIso;
          const jumpIso = coversToday ? now.iso : firstIso;
          setSelectedMonthIso(jumpIso.slice(0, 7));
          setOverviewMonthIso(jumpIso.slice(0, 7));
          setOverviewWeekStartIso(getMondayIso(jumpIso));
          setRosterWeekStartIso(getMondayIso(jumpIso));
          setBriefingDateIso(jumpIso);
          setHomeDailyIso(jumpIso);
        }
        if (!silent) {
          let msg = `Updated ${parsed.matchedCells} shift(s) (${formatIsoToDmy(firstIso)} – ${formatIsoToDmy(lastIso)}).`;
          if (hasClears) msg += ` Cleared ${parsed.clearedCells} blank/- cell(s).`;
          if (parsed.skippedOffRoster.length) msg += ` Skipped Off-Roster: ${parsed.skippedOffRoster.join(', ')}.`;
          showToast(msg);
        }
        return true;
      }, [agents, selectedYear, pushUndo, showToast]);

      const handleSyncSheet = useCallback(async (opts = {}) => {
        const silent = Boolean(opts && opts.silent);
        const urlToUse = String(opts.urlOverride !== undefined ? opts.urlOverride : sheetUrl).trim();
        if (!urlToUse) {
          if (!silent) showToast('Add your Google Sheet link in Sheet Sync & Paste first.');
          return false;
        }
        if (!silent) setIsSyncing(true);
        try {
          const csvUrl = toGoogleSheetCsvUrl(urlToUse);
          const resp = await fetch(csvUrl, { cache: 'no-store' });
          if (!resp.ok) throw new Error(`HTTP ${resp.status}`);
          const text = await resp.text();
          if (/^\s*<!doctype html/i.test(text) || /<html/i.test(text.slice(0, 200))) {
            throw new Error('Sheet appears private — publish it to web as CSV.');
          }
          return handleApplySpreadsheetText(text, 'AUTO', 'Sheet Sync', { silent, exactMatch: true });
        } catch (err) {
          if (!silent) showToast(`Sync failed (${err.message}). In Google Sheets use File -> Share -> Publish to web -> CSV, or Paste from Sheet.`);
          return false;
        } finally {
          if (!silent) setIsSyncing(false);
        }
      }, [sheetUrl, handleApplySpreadsheetText, showToast]);

      const initialSheetFetchedRef = useRef('');
      useEffect(() => {
        const cleanUrl = String(sheetUrl || '').trim();
        if (!cleanUrl || initialSheetFetchedRef.current === cleanUrl) return;
        initialSheetFetchedRef.current = cleanUrl;
        const savedSyncLabel = (() => {
          try { return String(localStorage.getItem(STORAGE_KEYS.LAST_SYNC) || ''); } catch (e) { return ''; }
        })();
        if (savedSyncLabel.startsWith('Pasted Sheet') && !hasUrlSheetParamRef.current && !autoSync) return;
        handleSyncSheet({ silent: true, urlOverride: cleanUrl });
      }, [sheetUrl, autoSync, handleSyncSheet]);

      useEffect(() => {
        if (!autoSync || !sheetUrl.trim()) return;
        const id = setInterval(() => {
          handleSyncSheet({ silent: true });
        }, 5 * 60 * 1000);
        return () => clearInterval(id);
      }, [autoSync, sheetUrl, handleSyncSheet]);

      // Live IST clock + automatic day rollover across all views
      useEffect(() => {
        const id = setInterval(() => {
          const next = getIstDateParts(new Date());
          setIstNow(next);
          if (next.iso !== lastKnownIsoRef.current) {
            const oldIso = lastKnownIsoRef.current;
            lastKnownIsoRef.current = next.iso;
            setHomeDailyIso((prev) => prev === oldIso ? next.iso : prev);
            setBriefingDateIso((prev) => prev === oldIso ? next.iso : prev);
            setOverviewWeekStartIso((prev) => prev === getMondayIso(oldIso) ? getMondayIso(next.iso) : prev);
            setRosterWeekStartIso((prev) => prev === getMondayIso(oldIso) ? getMondayIso(next.iso) : prev);
            setOverviewMonthIso((prev) => prev === oldIso.slice(0, 7) ? next.iso.slice(0, 7) : prev);
            setSelectedMonthIso((prev) => prev === oldIso.slice(0, 7) ? next.iso.slice(0, 7) : prev);
            if (typeof onDateRolloverRef.current === 'function') onDateRolloverRef.current(next, true);
          }
        }, 1000);
        return () => clearInterval(id);
      }, []);

      // Always-on silent daily rollover & refresh at 12:00 AM IST
      useEffect(() => {
        if (!midnightAutoSync) return;
        const runMidnightRollover = (nowOverride, forceRollover = false) => {
          const now = nowOverride || getIstDateParts(new Date());
          if (lastMidnightRunIsoRef.current === now.iso) return;
          if (!forceRollover && lastMidnightSyncStr && lastMidnightSyncStr.startsWith(now.dmy)) {
            lastMidnightRunIsoRef.current = now.iso;
            return;
          }
          const prevIso = lastKnownIsoRef.current;
          const isNewDay = forceRollover || prevIso !== now.iso;
          lastMidnightRunIsoRef.current = now.iso;
          lastKnownIsoRef.current = now.iso;
          if (isNewDay) {
            setIstNow(now);
            setHomeDailyIso(now.iso);
            setBriefingDateIso(now.iso);
            setOverviewWeekStartIso(getMondayIso(now.iso));
            setRosterWeekStartIso(getMondayIso(now.iso));
            setOverviewMonthIso(now.iso.slice(0, 7));
            if (prevIso && prevIso.slice(0, 7) !== now.iso.slice(0, 7)) {
              setSelectedMonthIso((prev) => prev === prevIso.slice(0, 7) ? now.iso.slice(0, 7) : prev);
            }
          }
          setLastMidnightSyncStr(`${now.dmy} ${now.timeStr.slice(0, 5)} IST`);
          if (sheetUrl.trim()) handleSyncSheet({ silent: true });
        };

        onDateRolloverRef.current = runMidnightRollover;
        runMidnightRollover();
        let timeoutId = null;
        const scheduleNext = () => {
          timeoutId = setTimeout(() => {
            runMidnightRollover(getIstDateParts(new Date()), true);
            scheduleNext();
          }, getMsUntilNextIstMidnight());
        };
        scheduleNext();
        const onVisibility = () => {
          if (!document.hidden) runMidnightRollover(getIstDateParts(new Date()));
        };
        document.addEventListener('visibilitychange', onVisibility);
        window.addEventListener('focus', onVisibility);
        return () => {
          onDateRolloverRef.current = null;
          if (timeoutId) clearTimeout(timeoutId);
          document.removeEventListener('visibilitychange', onVisibility);
          window.removeEventListener('focus', onVisibility);
        };
      }, [midnightAutoSync, lastMidnightSyncStr, sheetUrl, handleSyncSheet]);

      /* --------------------- Auth & Cell Action Handlers --------------------- */
      const handleAgentEmailLogin = (e) => {
        e.preventDefault();
        const clean = normalizeEmail(emailInput);
        if (!isValidEmail(clean)) {
          setEmailError('Enter a valid work email (e.g., email@razorpay.com).');
          return;
        }
        const matched = rosterAgents.find((a) => emailsMatchLoosely(a.email, clean));
        if (!matched) {
          const isOffRosterAdmin = adminAgents.some((a) => a.inRoster === false && emailsMatchLoosely(a.email, clean));
          if (isOffRosterAdmin) {
            setEmailError('This is an Admin-only account. Please click "Admin Unlock →" below.');
            return;
          }
          const missingEmailsCount = rosterAgents.filter((a) => !a.email).length;
          setEmailError(
            missingEmailsCount > 0
              ? `Email not linked on this browser (${missingEmailsCount} agent email(s) missing). Admin: open More ▾ → Team & Admins → Auto-Fill Emails.`
              : 'This email is not registered on the active roster. Admin: verify emails in More ▾ → Team & Admins.'
          );
          return;
        }
        const sessionEmail = normalizeEmail(matched.email || clean);
        setEmailError('');
        setAgentSessionEmail(sessionEmail);
        try { localStorage.setItem(STORAGE_KEYS.AGENT_SESSION_EMAIL, sessionEmail); } catch (err) {}
        setAgentSubTab('schedule');
        showToast(`Welcome back, ${matched.empName}!`);
      };

      const handleAgentSignOut = () => {
        setAgentSessionEmail('');
        try { localStorage.removeItem(STORAGE_KEYS.AGENT_SESSION_EMAIL); } catch (err) {}
        setEmailInput('');
        setEmailError('');
      };

      const handleOpenUnlock = () => {
        setUnlockError('');
        setUnlockPassInput('');
        setUnlockAdminKey(adminAgents.length ? getAgentKey(adminAgents[0]) : '');
        setShowUnlockModal(true);
      };

      const handleUnlockSubmit = (e) => {
        e.preventDefault();
        const picked = adminAgents.find((a) => getAgentKey(a) === unlockAdminKey) || (adminAgents.length === 1 ? adminAgents[0] : null);
        if (!picked) {
          setUnlockError('Please select a valid Admin.');
          return;
        }
        if (String(unlockPassInput || '') !== String(sharedPasscode || DEFAULT_SHARED_PASSCODE)) {
          setUnlockError('Incorrect Admin passcode.');
          return;
        }
        const k = getAgentKey(picked);
        setAdminSessionKey(k);
        try { localStorage.setItem(STORAGE_KEYS.ADMIN_SESSION_KEY, k); } catch (err) {}
        setShowUnlockModal(false);
        setUnlockPassInput('');
        setUnlockError('');
        setActiveTab('Today');
        showToast(`Unlocked Admin: ${picked.empName}`);
      };

      const handleAdminLock = () => {
        setAdminSessionKey('');
        try { localStorage.removeItem(STORAGE_KEYS.ADMIN_SESSION_KEY); } catch (err) {}
        setShowMoreMenu(false);
        showToast('Admin locked.');
      };

      const handleCellChange = useCallback((agentKey, iso, newCode) => {
        pushUndo(`Edit ${agentKey} ${formatIsoToDmy(iso)}`);
        setCells((prev) => {
          const next = JSON.parse(JSON.stringify(prev));
          if (!next[agentKey]) next[agentKey] = {};
          const clean = String(newCode || '').toUpperCase();
          if (!clean) delete next[agentKey][iso];
          else next[agentKey][iso] = clean;
          return next;
        });
      }, [pushUndo]);

      const handleClearWeek = useCallback((wkIsos) => {
        pushUndo(`Clear week ${formatIsoToShortDmy(wkIsos[0])} – ${formatIsoToShortDmy(wkIsos[wkIsos.length - 1])}`);
        setCells((prev) => {
          const next = JSON.parse(JSON.stringify(prev));
          rosterAgents.forEach((a) => {
            const k = getAgentKey(a);
            if (!next[k]) return;
            wkIsos.forEach((iso) => { delete next[k][iso]; });
          });
          return next;
        });
        showToast('Week cleared (click Undo anytime to restore).');
      }, [rosterAgents, pushUndo, showToast]);

      const handleQuickFillBlankWeek = useCallback((monIso) => {
        const endIso = addDaysIso(monIso, 6);
        pushUndo(`Auto-fill blank week ${formatIsoToShortDmy(monIso)}`);
        const draft = generateBalancedScheduleForRange(rosterAgents, monIso, endIso, 3);
        setCells((prev) => {
          const next = JSON.parse(JSON.stringify(prev));
          rosterAgents.forEach((a) => {
            const k = getAgentKey(a);
            if (!next[k]) next[k] = {};
            Object.entries(draft[k] || {}).forEach(([iso, code]) => {
              if (!next[k][iso]) next[k][iso] = code;
            });
          });
          return next;
        });
        showToast(`Auto-filled week ${formatIsoToShortDmy(monIso)} – ${formatIsoToShortDmy(endIso)}.`);
      }, [rosterAgents, pushUndo, showToast]);

      /* --------------------- Draft & Auto-Plan Handlers --------------------- */
      const handleApplyDraft = useCallback((draft) => {
        if (!draft || !draft.cells) return;
        pushUndo(`Apply ${draft.label} (${draft.scopeLabel})`);
        setCells((prev) => {
          const next = JSON.parse(JSON.stringify(prev));
          Object.entries(draft.cells).forEach(([k, isoMap]) => {
            if (!next[k]) next[k] = {};
            Object.entries(isoMap).forEach(([iso, code]) => { next[k][iso] = code; });
          });
          return next;
        });
        setAppliedDraftId(draft.id);
        setSelectedMonthIso(draft.startIso.slice(0, 7));
        setRosterWeekStartIso(getMondayIso(draft.startIso));
        const analytics = computeDraftAnalytics(draft, rosterAgents, planMinHc);
        showToast(`Applied ${draft.label} (${draft.scopeLabel}) · Lowest day: ${analytics.minDayHc} HC.`);
      }, [rosterAgents, planMinHc, pushUndo, showToast]);

      const handleGenerateFourDrafts = useCallback((customSeed) => {
        if (!rosterAgents.length) { showToast('No in-roster agents available.'); return; }
        const bounds = resolvePlanDateBounds();
        const sd = customSeed !== undefined ? customSeed : Math.floor(Math.random() * 10);
        const drafts = DRAFT_VARIANTS.map((v) =>
          buildRosterDraftVariant({
            id: `DRAFT-${v.idx + 1}-${Date.now()}`,
            label: v.label,
            strategyName: v.strategyName,
            description: v.description,
            rosterAgents,
            startIso: bounds.startIso,
            endIso: bounds.endIso,
            scopeKey: bounds.scopeKey,
            scopeLabel: bounds.scopeLabel,
            minCheckers: planMinCheckers,
            minHc: planMinHc,
            hcSplitMode: planSplitMode,
            hcSplitRules: planHcSplitRules,
            woPattern: planWoPattern,
            wkndAutoCapture,
            wkndMinHc,
            wkndMaxHc: Math.max(wkndMinHc, wkndMaxHc),
            autoCaptureScope,
            holidaysMap,
            holidayMode,
            holidayMinHc,
            variantIdx: v.idx,
            seed: sd
          })
        ).filter(Boolean);
        setSavedDrafts(drafts);
        if (drafts.length) setSelectedDraftId(drafts[0].id);
        showToast(`Generated 4 draft options for ${bounds.scopeLabel}.`);
      }, [rosterAgents, resolvePlanDateBounds, planMinCheckers, planMinHc, planSplitMode, planHcSplitRules, planWoPattern, wkndAutoCapture, wkndMinHc, wkndMaxHc, autoCaptureScope, holidaysMap, holidayMode, holidayMinHc, showToast]);

      const handleShuffleOneDraft = useCallback((variantIdx) => {
        const bounds = resolvePlanDateBounds();
        const v = DRAFT_VARIANTS[variantIdx];
        if (!v) return;
        const fresh = buildRosterDraftVariant({
          id: `DRAFT-${v.idx + 1}-${Date.now()}`,
          label: v.label,
          strategyName: v.strategyName,
          description: v.description,
          rosterAgents,
          startIso: bounds.startIso,
          endIso: bounds.endIso,
          scopeKey: bounds.scopeKey,
          scopeLabel: bounds.scopeLabel,
          minCheckers: planMinCheckers,
          minHc: planMinHc,
          hcSplitMode: planSplitMode,
          hcSplitRules: planHcSplitRules,
          woPattern: planWoPattern,
          wkndAutoCapture,
          wkndMinHc,
          wkndMaxHc: Math.max(wkndMinHc, wkndMaxHc),
          autoCaptureScope,
          holidaysMap,
          holidayMode,
          holidayMinHc,
          variantIdx: v.idx,
          seed: Math.floor(Math.random() * 50)
        });
        if (!fresh) return;
        setSavedDrafts((prev) => prev.map((d) => d.variantIdx === variantIdx ? fresh : d));
        setSelectedDraftId(fresh.id);
        showToast(`Shuffled ${v.label} (${v.strategyName}).`);
      }, [rosterAgents, resolvePlanDateBounds, planMinCheckers, planMinHc, planSplitMode, planHcSplitRules, planWoPattern, wkndAutoCapture, wkndMinHc, wkndMaxHc, autoCaptureScope, holidaysMap, holidayMode, holidayMinHc, showToast]);

      const handleQuickAutoGenerate = useCallback(() => {
        if (!rosterAgents.length) return;
        const bounds = resolvePlanDateBounds();
        const draft = buildRosterDraftVariant({
          id: `AUTO-${Date.now()}`,
          label: 'Draft 1',
          strategyName: 'Auto 5W / 2WO',
          description: 'Generated directly into the active roster.',
          rosterAgents,
          startIso: bounds.startIso,
          endIso: bounds.endIso,
          scopeKey: bounds.scopeKey,
          scopeLabel: bounds.scopeLabel,
          minCheckers: planMinCheckers,
          minHc: planMinHc,
          hcSplitMode: planSplitMode,
          hcSplitRules: planHcSplitRules,
          woPattern: planWoPattern,
          wkndAutoCapture,
          wkndMinHc,
          wkndMaxHc: Math.max(wkndMinHc, wkndMaxHc),
          autoCaptureScope,
          holidaysMap,
          holidayMode,
          holidayMinHc,
          variantIdx: 0,
          seed: Math.floor(Math.random() * 12)
        });
        if (!draft) return;
        handleApplyDraft(draft);
      }, [rosterAgents, resolvePlanDateBounds, planMinCheckers, planMinHc, planSplitMode, planHcSplitRules, planWoPattern, wkndAutoCapture, wkndMinHc, wkndMaxHc, autoCaptureScope, holidaysMap, holidayMode, holidayMinHc, handleApplyDraft]);

      const handleRebalanceMcOnly = useCallback(() => {
        const bounds = resolvePlanDateBounds();
        const isos = getDatesInRange(bounds.startIso, bounds.endIso);
        const checkerCounts = {};
        rosterAgents.forEach((a) => { checkerCounts[getAgentKey(a)] = 0; });
        let changed = 0;
        pushUndo(`Rebalance M/C (${bounds.scopeLabel})`);
        setCells((prev) => {
          const next = JSON.parse(JSON.stringify(prev));
          isos.forEach((iso, idx) => {
            const dow = parseIsoUtc(iso).getUTCDay();
            const dIdx = dow === 0 ? 6 : dow - 1;
            const workingKeys = rosterAgents
              .map((a) => getAgentKey(a))
              .filter((k) => {
                const c = String((next[k] && next[k][iso]) || '').toUpperCase();
                return c === 'M' || c === 'C' || c === 'P';
              });
            if (!workingKeys.length) return;
            const split = (wkndAutoCapture && isAutoCaptureTargetDay(dIdx, autoCaptureScope) && workingKeys.length <= 4)
              ? resolveAutoCaptureSplit(workingKeys.length)
              : resolveMakerCheckerSplit(workingKeys.length, planSplitMode, planHcSplitRules, planMinCheckers);
            const sorted = workingKeys.slice().sort((ka, kb) => {
              const cDiff = (checkerCounts[ka] || 0) - (checkerCounts[kb] || 0);
              if (cDiff !== 0) return cDiff;
              return ((ka.charCodeAt(ka.length - 1) + idx) % 7) - ((kb.charCodeAt(kb.length - 1) + idx) % 7);
            });
            const checkerSet = new Set(sorted.slice(0, split.checkers));
            workingKeys.forEach((k) => {
              const target = checkerSet.has(k) ? 'C' : 'M';
              if (next[k][iso] !== target) {
                next[k][iso] = target;
                changed++;
              }
              if (target === 'C') checkerCounts[k] = (checkerCounts[k] || 0) + 1;
            });
          });
          return next;
        });
        showToast(changed > 0 ? `Rebalanced ${changed} Maker/Checker shift(s) while keeping Week Offs intact.` : 'All M/C splits already match your rule.');
      }, [resolvePlanDateBounds, rosterAgents, wkndAutoCapture, autoCaptureScope, planSplitMode, planHcSplitRules, planMinCheckers, pushUndo, showToast]);

      const handleAutoCaptureApplyNow = useCallback((customStartIso, customEndIso) => {
        const bounds = (customStartIso && customEndIso)
          ? { startIso: customStartIso, endIso: customEndIso, scopeLabel: `${formatIsoToShortDmy(customStartIso)} – ${formatIsoToShortDmy(customEndIso)}` }
          : resolvePlanDateBounds();
        const isos = getDatesInRange(bounds.startIso, bounds.endIso);
        const targetMin = Math.max(1, Math.min(rosterAgents.length, wkndMinHc));
        const targetMax = Math.max(targetMin, Math.min(rosterAgents.length, wkndMaxHc));
        let daysAdjusted = 0;
        const checkerCount = {};
        rosterAgents.forEach((a) => { checkerCount[getAgentKey(a)] = 0; });

        pushUndo(`Auto-Capture ${targetMin}–${targetMax} HC (${bounds.scopeLabel})`);
        setCells((prev) => {
          const next = JSON.parse(JSON.stringify(prev));
          isos.forEach((iso, idx) => {
            const dow = parseIsoUtc(iso).getUTCDay();
            const dIdx = dow === 0 ? 6 : dow - 1;
            if (!isAutoCaptureTargetDay(dIdx, autoCaptureScope)) return;
            const mOrCKeys = [];
            const woKeys = [];
            rosterAgents.forEach((a) => {
              const k = getAgentKey(a);
              const c = String((next[k] && next[k][iso]) || '').toUpperCase();
              if (c === 'M' || c === 'C' || c === 'P') mOrCKeys.push(k);
              else if (c === 'WO') woKeys.push(k);
            });
            if (!mOrCKeys.length && !woKeys.length) return;
            let dayChanged = false;
            while (mOrCKeys.length > targetMax) {
              const moveKey = mOrCKeys.pop();
              if (!next[moveKey]) next[moveKey] = {};
              next[moveKey][iso] = 'WO';
              woKeys.push(moveKey);
              dayChanged = true;
            }
            while (mOrCKeys.length < targetMin && woKeys.length > 0) {
              const bringKey = woKeys.shift();
              if (!next[bringKey]) next[bringKey] = {};
              next[bringKey][iso] = 'M';
              mOrCKeys.push(bringKey);
              dayChanged = true;
            }
            const split = resolveAutoCaptureSplit(mOrCKeys.length);
            const sorted = mOrCKeys.slice().sort((ka, kb) => {
              const diff = (checkerCount[ka] || 0) - (checkerCount[kb] || 0);
              if (diff !== 0) return diff;
              return ((ka.charCodeAt(ka.length - 1) + idx) % 7) - ((kb.charCodeAt(kb.length - 1) + idx) % 7);
            });
            const checkerSet = new Set(sorted.slice(0, split.checkers));
            mOrCKeys.forEach((k) => {
              const desired = checkerSet.has(k) ? 'C' : 'M';
              if (next[k][iso] !== desired) {
                next[k][iso] = desired;
                dayChanged = true;
              }
              if (desired === 'C') checkerCount[k] = (checkerCount[k] || 0) + 1;
            });
            if (dayChanged) daysAdjusted += 1;
          });
          return next;
        });
        showToast(
          daysAdjusted > 0
            ? `Auto-captured ${daysAdjusted} ${getAutoCaptureScopeLabel(autoCaptureScope)} day(s) to ${targetMin}–${targetMax} HC (1 Checker).`
            : `All ${getAutoCaptureScopeLabel(autoCaptureScope)} days in ${bounds.scopeLabel} already match ${targetMin}–${targetMax} HC (1 Checker).`
        );
      }, [resolvePlanDateBounds, rosterAgents, wkndMinHc, wkndMaxHc, autoCaptureScope, pushUndo, showToast]);

      /* --------------------- Holiday Calendar Handlers --------------------- */
      const handleAutoFetchHolidays = useCallback(async (yrOverride) => {
        const yr = Number(yrOverride || holidayYear) || 2026;
        setIsFetchingHolidays(true);
        try {
          const { holidays: fetched, usedLiveApi } = await fetchLiveCalendarHolidays(yr);
          let addedCount = 0;
          setHolidays((prev) => {
            const merged = new Map();
            prev.forEach((h) => merged.set(h.iso, h));
            fetched.forEach((h) => {
              if (!merged.has(h.iso)) {
                merged.set(h.iso, h);
                addedCount += 1;
              }
            });
            return Array.from(merged.values()).sort((a, b) => a.iso.localeCompare(b.iso));
          });
          showToast(
            addedCount > 0
              ? `Fetched ${addedCount} new holiday(s) for ${yr} (${usedLiveApi ? 'Live Calendar + Karnataka' : 'Karnataka/India Calendar'}).`
              : `${yr} calendar is already up to date (${fetched.length} holidays loaded).`
          );
        } finally {
          setIsFetchingHolidays(false);
        }
      }, [holidayYear, showToast]);

      const handleImportIcsText = useCallback((icsText, sourceName) => {
        const parsed = parseIcsHolidays(icsText);
        if (!parsed.length) {
          showToast('No calendar holiday events found in that .ics file.');
          return false;
        }
        let added = 0;
        setHolidays((prev) => {
          const merged = new Map();
          prev.forEach((h) => merged.set(h.iso, h));
          parsed.forEach((h) => {
            if (!merged.has(h.iso)) added += 1;
            merged.set(h.iso, h);
          });
          return Array.from(merged.values()).sort((a, b) => a.iso.localeCompare(b.iso));
        });
        showToast(`Imported ${parsed.length} holiday event(s) (${added} new) from ${sourceName}.`);
        return true;
      }, [showToast]);

      const handleUploadIcsFile = (e) => {
        const f = e.target.files && e.target.files[0];
        if (!f) return;
        const reader = new FileReader();
        reader.onload = () => handleImportIcsText(String(reader.result || ''), f.name);
        reader.readAsText(f);
        e.target.value = '';
      };

      const handleFetchIcsUrl = async () => {
        const url = icsUrlInput.trim();
        if (!url) { showToast('Paste a public .ics calendar URL first.'); return; }
        setIsFetchingHolidays(true);
        try {
          const resp = await fetch(url, { cache: 'no-store' });
          if (!resp.ok) throw new Error(`HTTP ${resp.status}`);
          const text = await resp.text();
          if (handleImportIcsText(text, 'Calendar URL')) setIcsUrlInput('');
        } catch (err) {
          showToast(`Unable to fetch URL directly (${err.message}). Download the .ics file and use Upload .ics.`);
        } finally {
          setIsFetchingHolidays(false);
        }
      };

      const handleAddCustomHoliday = (e) => {
        e.preventDefault();
        if (!/^\d{4}-\d{2}-\d{2}$/.test(customHolDate) || !customHolName.trim()) {
          showToast('Enter both a valid date and holiday name.');
          return;
        }
        const entry = { iso: customHolDate, name: customHolName.trim(), type: customHolType === 'OH' ? 'OH' : 'MH', source: 'Custom' };
        setHolidays((prev) => normalizeHolidaysList(prev.filter((h) => h.iso !== entry.iso).concat([entry])));
        setHolidayYear(Number(customHolDate.slice(0, 4)));
        setCustomHolName('');
        showToast(`Added ${entry.type}: ${entry.name} (${formatIsoToDmy(entry.iso)}).`);
      };

      const handleToggleHolidayType = (iso) => {
        setHolidays((prev) => prev.map((h) => h.iso === iso ? { ...h, type: h.type === 'OH' ? 'MH' : 'OH' } : h));
      };

      const handleDeleteHoliday = (iso) => {
        setHolidays((prev) => prev.filter((h) => h.iso !== iso));
        showToast('Holiday removed.');
      };

      const handleOpenHolidaySchedule = (hol) => {
        if (!hol) return;
        const initialMap = {};
        rosterAgents.forEach((a) => {
          const k = getAgentKey(a);
          initialMap[k] = (cells[k] && cells[k][hol.iso]) || hol.type;
        });
        setHolDraftAssignments(initialMap);
        setHolAutoStaffHc(Math.min(rosterAgents.length, Math.max(1, holidayMinHc || 3)));
        setActiveHolidayModal(hol);
      };

      const handleApplyHolAutoStaff = (targetHc) => {
        if (!activeHolidayModal) return;
        const count = Math.max(0, Math.min(rosterAgents.length, Number(targetHc) || 0));
        const holCode = activeHolidayModal.type === 'OH' ? 'OH' : 'MH';
        const nextMap = {};
        const split = resolveAutoCaptureSplit(count);
        rosterAgents.forEach((a, idx) => {
          const k = getAgentKey(a);
          nextMap[k] = idx < count ? (idx < split.checkers ? 'C' : 'M') : holCode;
        });
        setHolDraftAssignments(nextMap);
      };

      const handleSaveHolidaySchedule = () => {
        if (!activeHolidayModal) return;
        const iso = activeHolidayModal.iso;
        pushUndo(`Schedule holiday ${activeHolidayModal.name} (${formatIsoToDmy(iso)})`);
        setCells((prev) => {
          const next = JSON.parse(JSON.stringify(prev));
          rosterAgents.forEach((a) => {
            const k = getAgentKey(a);
            if (!next[k]) next[k] = {};
            const code = holDraftAssignments[k];
            if (!code) delete next[k][iso];
            else next[k][iso] = code;
          });
          return next;
        });
        setSelectedMonthIso(iso.slice(0, 7));
        setRosterWeekStartIso(getMondayIso(iso));
        showToast(`Saved agent schedule for ${activeHolidayModal.name} (${formatIsoToDmy(iso)}).`);
        setActiveHolidayModal(null);
      };

      const handleQuickStaffHoliday = (hol, mode) => {
        const holCode = hol.type === 'OH' ? 'OH' : 'MH';
        pushUndo(`${mode === 'ALL' ? `All ${holCode}` : `Auto-staff ${holidayMinHc} HC`} — ${hol.name}`);
        setCells((prev) => {
          const next = JSON.parse(JSON.stringify(prev));
          if (mode === 'ALL') {
            rosterAgents.forEach((a) => {
              const k = getAgentKey(a);
              if (!next[k]) next[k] = {};
              next[k][hol.iso] = holCode;
            });
          } else {
            const staffCount = Math.min(rosterAgents.length, Math.max(1, holidayMinHc || 3));
            const split = resolveAutoCaptureSplit(staffCount);
            rosterAgents.forEach((a, idx) => {
              const k = getAgentKey(a);
              if (!next[k]) next[k] = {};
              next[k][hol.iso] = idx < staffCount ? (idx < split.checkers ? 'C' : 'M') : holCode;
            });
          }
          return next;
        });
        setSelectedMonthIso(hol.iso.slice(0, 7));
        setRosterWeekStartIso(getMondayIso(hol.iso));
        showToast(
          mode === 'ALL'
            ? `Stamped ${holCode} for all ${rosterAgents.length} agents on ${hol.name}.`
            : `Auto-scheduled ${Math.min(rosterAgents.length, holidayMinHc)} working agents (1 Checker) + ${holCode} for rest on ${hol.name}.`
        );
      };

      const rosterWeekAutoCaptureIssues = useMemo(() => {
        if (!wkndAutoCapture) return [];
        const wkIsos = Array.from({ length: 7 }, (_, i) => addDaysIso(rosterWeekStartIso, i));
        const issues = [];
        wkIsos.forEach((iso) => {
          const dow = parseIsoUtc(iso).getUTCDay();
          const dIdx = dow === 0 ? 6 : dow - 1;
          if (!isAutoCaptureTargetDay(dIdx, autoCaptureScope)) return;
          let mc = 0; let c = 0; let m = 0; let wo = 0;
          rosterAgents.forEach((a) => {
            const code = String((cells[getAgentKey(a)] && cells[getAgentKey(a)][iso]) || '').toUpperCase();
            if (code === 'M' || code === 'P') { mc += 1; m += 1; }
            else if (code === 'C') { mc += 1; c += 1; }
            else if (code === 'WO') wo += 1;
          });
          if (mc === 0 && wo === 0) return;
          const expected = resolveAutoCaptureSplit(mc);
          if (mc < wkndMinHc || mc > wkndMaxHc || c !== expected.checkers || m !== expected.makers) {
            issues.push({ iso, label: `${DAY_SHORT[dow]} ${formatIsoToShortDmy(iso)} (${mc} HC: ${m}M/${c}C)` });
          }
        });
        return issues;
      }, [wkndAutoCapture, rosterWeekStartIso, autoCaptureScope, rosterAgents, cells, wkndMinHc, wkndMaxHc]);

      const filteredHolidays = useMemo(() => {
        return holidays.filter((h) => {
          if (holidayFilter === 'UPCOMING') return h.iso >= istNow.iso;
          if (!h.iso.startsWith(`${holidayYear}-`)) return false;
          if (holidayFilter === 'MH') return h.type === 'MH';
          if (holidayFilter === 'OH') return h.type === 'OH';
          return true;
        });
      }, [holidays, holidayYear, holidayFilter, istNow.iso]);

      /* --------------------- Bulk Add / CSV / Template Handlers --------------------- */
      const openAddShiftsModal = (tab = 'bulk', fromIso, toIso) => {
        setDataModalTab(tab);
        if (fromIso) setBulkFromIso(fromIso);
        if (toIso) setBulkToIso(toIso);
        setBulkSelectedKeys(rosterAgents.map((a) => getAgentKey(a)));
        setShowDataModal(true);
      };

      const handleApplyBulkFill = () => {
        const range = getDatesInRange(bulkFromIso, bulkToIso).filter((iso) => {
          const dow = parseIsoUtc(iso).getUTCDay();
          const wknd = dow === 0 || dow === 6;
          if (bulkDayFilter === 'WEEKEND') return wknd;
          if (bulkDayFilter === 'WEEKDAY') return !wknd;
          return true;
        });
        const targets = bulkSelectedKeys.filter((k) => rosterAgents.some((a) => getAgentKey(a) === k));
        if (!range.length || !targets.length) {
          showToast('Choose a valid date range and at least 1 roster agent.');
          return;
        }
        let touched = 0;
        pushUndo(`Bulk fill ${bulkShiftCode || 'Clear'} (${formatIsoToShortDmy(range[0])}–${formatIsoToShortDmy(range[range.length - 1])})`);
        setCells((prev) => {
          const next = JSON.parse(JSON.stringify(prev));
          targets.forEach((k) => {
            if (!next[k]) next[k] = {};
            range.forEach((iso) => {
              if (bulkOnlyEmpty && next[k][iso]) return;
              if (!bulkShiftCode) delete next[k][iso];
              else next[k][iso] = bulkShiftCode;
              touched++;
            });
          });
          return next;
        });
        setSelectedMonthIso(range[0].slice(0, 7));
        setRosterWeekStartIso(getMondayIso(range[0]));
        setShowDataModal(false);
        showToast(`Updated ${touched} cell(s).`);
      };

      const handleUploadCsvFile = (e) => {
        const f = e.target.files && e.target.files[0];
        if (!f) return;
        const reader = new FileReader();
        reader.onload = () => {
          if (handleApplySpreadsheetText(String(reader.result || ''), pasteDateOrder, f.name, { exactMatch: pasteExactMatch })) {
            setShowDataModal(false);
          }
        };
        reader.readAsText(f);
        e.target.value = '';
      };

      const handleExportMonthCsv = () => {
        const header = ['Emp ID', 'Agent Name', ...selectedMonthIsos.map((i) => formatIsoToDmy(i))];
        const rows = rosterAgents.map((a) => {
          const k = getAgentKey(a);
          return [a.empId, `"${a.empName}"`, ...selectedMonthIsos.map((i) => (cells[k] && cells[k][i]) || '')].join(',');
        });
        const csv = [header.join(','), ...rows].join('\n');
        const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
        const url = URL.createObjectURL(blob);
        const link = document.createElement('a');
        link.href = url;
        link.download = `vcip-roster-${selectedMonthIso}.csv`;
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
        URL.revokeObjectURL(url);
        showToast(`Downloaded vcip-roster-${selectedMonthIso}.csv`);
      };

      const handleCopyMonthTemplate = () => {
        const header = ['Emp ID', 'Agent Name', ...selectedMonthIsos.map((i) => formatIsoToDmy(i))].join('\t');
        const rows = rosterAgents.map((a) => {
          const k = getAgentKey(a);
          return [a.empId, a.empName, ...selectedMonthIsos.map((i) => (cells[k] && cells[k][i]) || '')].join('\t');
        });
        if (copyTextSafe([header, ...rows].join('\n'))) showToast(`Copied ${selectedMonthLabel} TSV template.`);
      };

      /* --------------------- Members, Publish, Logo, Passcode & Requests --------------------- */
      const handleAddMember = (e) => {
        e.preventDefault();
        const empId = newMemId.trim().toUpperCase();
        const empName = newMemName.trim();
        const email = normalizeEmail(newMemEmail);
        if (!empId || !empName) { showToast('Enter both Emp ID and Name.'); return; }
        if (agents.some((a) => getAgentKey(a) === empId)) { showToast(`${empId} already exists.`); return; }
        setAgents((prev) => [...prev, { empId, empName, email, isAdmin: newMemIsAdmin, inRoster: newMemInRoster }]);
        setNewMemId(''); setNewMemName(''); setNewMemEmail(''); setNewMemIsAdmin(false); setNewMemInRoster(true);
        showToast(`Added ${empName} (${empId}).`);
      };

      const handleUpdateMember = (empKey, patch) => {
        setAgents((prev) => {
          const cur = prev.find((a) => getAgentKey(a) === empKey);
          if (!cur) return prev;
          if (patch.isAdmin === false && cur.isAdmin && prev.filter((a) => a.isAdmin).length <= 1) {
            showToast('At least one Admin must remain.');
            return prev;
          }
          return prev.map((a) => getAgentKey(a) === empKey ? { ...a, ...patch } : a);
        });
      };

      const handleDeleteMember = (empKey) => {
        const cur = agents.find((a) => getAgentKey(a) === empKey);
        if (!cur) return;
        if (cur.isAdmin && adminAgents.length <= 1) {
          showToast('Cannot delete the last remaining Admin.');
          return;
        }
        setAgents((prev) => prev.filter((a) => getAgentKey(a) !== empKey));
        showToast(`Removed ${cur.empName}.`);
      };

      const handleRestoreDefaultEmails = () => {
        const defaults = buildDefaultAgents();
        let filled = 0;
        setAgents((prev) => prev.map((a) => {
          if (a.email && isValidEmail(a.email)) return a;
          const compactId = getAgentKey(a).replace(/[^A-Z0-9]/g, '');
          const canon = canonicalNameForMatch(a.empName);
          const def = (compactId ? defaults.find((d) => d.empId.replace(/[^A-Z0-9]/g, '') === compactId) : null)
            || defaults.find((d) => canonicalNameForMatch(d.empName) === canon)
            || (canon.split(' ')[0] === 'parmita' ? defaults.find((d) => d.empId === 'RZP8730') : null);
          if (def && def.email) {
            filled += 1;
            return { ...a, email: normalizeEmail(def.email) };
          }
          return a;
        }));
        showToast(filled > 0 ? `Auto-filled ${filled} missing team email(s).` : 'All matching team emails are already filled.');
      };

      const handleCopyTeamShareLink = () => {
        const baseUrl = `${window.location.origin}${window.location.pathname}`;
        const shareUrl = sheetUrl.trim()
          ? `${baseUrl}?sheet=${encodeURIComponent(sheetUrl.trim())}`
          : baseUrl;
        if (copyTextSafe(shareUrl)) {
          showToast(
            sheetUrl.trim()
              ? 'Copied Team Link with live Google Sheet sync!'
              : 'Copied dashboard link (use Publish to Team or a published Google Sheet CSV URL to sync across devices).'
          );
        }
      };

      const handleResetToPublishedDefaults = useCallback(() => {
        const snap = (typeof window !== 'undefined' && window.__VCIP_SNAPSHOT__ && typeof window.__VCIP_SNAPSHOT__ === 'object')
          ? window.__VCIP_SNAPSHOT__
          : null;
        const freshAgents = snap && Array.isArray(snap.agents) && snap.agents.length > 0
          ? normalizeLoadedAgents(snap.agents)
          : buildDefaultAgents();
        const freshCells = snap && snap.cells && typeof snap.cells === 'object' && Object.keys(snap.cells).length > 0
          ? snap.cells
          : buildDefaultCells(freshAgents);
        const freshHolidays = snap && Array.isArray(snap.holidays) && snap.holidays.length > 0
          ? normalizeHolidaysList(snap.holidays)
          : buildDefaultHolidays();
        setAgents(freshAgents);
        setCells(freshCells);
        setHolidays(freshHolidays);
        setLastSyncStr((snap && snap.lastSyncStr) || 'Ready');
        if (snap && snap.sheetUrl) setSheetUrl(String(snap.sheetUrl).trim());
        if (snap && snap.version) {
          try { localStorage.setItem(STORAGE_KEYS.SNAPSHOT_VERSION, String(snap.version)); } catch (e) {}
        }
        try { localStorage.setItem(STORAGE_KEYS.TOPPED_UP, '1'); } catch (e) {}
        setConfirmCacheReset(false);
        setEmailError('');
        showToast('Refreshed to the latest published team roster.');
      }, [showToast]);

      const buildPublishedSnapshotPayload = useCallback(() => {
        const now = getIstDateParts(new Date());
        const publisher = loggedInAdmin && loggedInAdmin.inRoster !== false ? loggedInAdmin.empName : 'Admin';
        return {
          version: Date.now(),
          publishedAt: `${now.dmy} ${now.timeStr.slice(0, 5)} IST`,
          publishedBy: publisher,
          agents,
          cells,
          holidays,
          sheetUrl: String(sheetUrl || '').trim(),
          lastSyncStr: `Published · ${now.dmy} ${now.timeStr.slice(0, 5)} IST`
        };
      }, [loggedInAdmin, agents, cells, holidays, sheetUrl]);

      const buildSnapshotScriptTag = (snap) => {
        const safeJson = JSON.stringify(snap)
          .replace(/</g, '\\u003c')
          .replace(/\u2028/g, '\\u2028')
          .replace(/\u2029/g, '\\u2029');
        return '<script id="vcip-published-snapshot">window.__VCIP_SNAPSHOT__ = ' + safeJson + ';<' + '/script>';
      };

      const handleDownloadPublishedIndexHtml = async () => {
        setIsPublishing(true);
        setPublishError('');
        try {
          const snap = buildPublishedSnapshotPayload();
          const snapTag = buildSnapshotScriptTag(snap);
          const fetchTarget = window.location.pathname && window.location.pathname !== '/'
            ? window.location.pathname
            : './index.html';
          let htmlText = '';
          try {
            const resp = await fetch(window.location.href, { cache: 'no-store' });
            if (resp.ok) htmlText = await resp.text();
          } catch (e1) {}
          if (!htmlText || !htmlText.includes('id="vcip-published-snapshot"')) {
            try {
              const resp2 = await fetch(fetchTarget, { cache: 'no-store' });
              if (resp2.ok) htmlText = await resp2.text();
            } catch (e2) {}
          }
          if (!htmlText || !htmlText.includes('</head>')) {
            setPublishError('Direct index.html download works from your live GitHub Pages site. From Preview, click "Copy Snapshot Line" below and replace the <script id="vcip-published-snapshot"> line in index.html on GitHub.');
            return;
          }
          const openTag = '<script id="vcip-published-snapshot">';
          const closeTag = '<' + '/script>';
          const snapRegex = new RegExp(openTag + '[\\s\\S]*?' + closeTag);
          const updatedHtml = htmlText.includes('id="vcip-published-snapshot"')
            ? htmlText.replace(snapRegex, () => snapTag)
            : htmlText.replace('</head>', () => `  ${snapTag}\n</head>`);
          const blob = new Blob([updatedHtml], { type: 'text/html;charset=utf-8;' });
          const url = URL.createObjectURL(blob);
          const link = document.createElement('a');
          link.href = url;
          link.download = 'index.html';
          document.body.appendChild(link);
          link.click();
          document.body.removeChild(link);
          URL.revokeObjectURL(url);
          try { localStorage.setItem(STORAGE_KEYS.SNAPSHOT_VERSION, String(snap.version)); } catch (e) {}
          setLastSyncStr(snap.lastSyncStr);
          showToast('Downloaded updated index.html! Commit it to GitHub Pages so every teammate gets your exact roster.');
        } catch (err) {
          setPublishError(`Could not generate file: ${(err && err.message) || 'Unknown error'}`);
        } finally {
          setIsPublishing(false);
        }
      };

      const handleCopySnapshotTag = () => {
        const snap = buildPublishedSnapshotPayload();
        const tag = buildSnapshotScriptTag(snap);
        if (copyTextSafe(tag)) {
          try { localStorage.setItem(STORAGE_KEYS.SNAPSHOT_VERSION, String(snap.version)); } catch (e) {}
          setLastSyncStr(snap.lastSyncStr);
          setPublishCopied(true);
          setTimeout(() => setPublishCopied(false), 2400);
          showToast('Copied snapshot line! Replace <script id="vcip-published-snapshot"> in index.html on GitHub.');
        } else {
          setPublishError('Clipboard access blocked — please use Download Updated index.html from your live site.');
        }
      };

      const handleUploadLogoFile = (e) => {
        const f = e.target.files && e.target.files[0];
        if (!f) return;
        const reader = new FileReader();
        reader.onload = () => {
          setLogoData(String(reader.result || ''));
          showToast('Updated dashboard logo.');
        };
        reader.readAsDataURL(f);
        e.target.value = '';
      };

      const openRequestModal = (type = 'SL') => {
        setReqType(type);
        setReqFromIso(istNow.iso);
        setReqToIso(istNow.iso);
        setReqSwapWithKey('');
        setReqReason('');
        setShowRequestModal(true);
      };

      const handleSubmitRequest = (e) => {
        e.preventDefault();
        const actor = loggedInAgent || (loggedInAdmin && loggedInAdmin.inRoster !== false ? loggedInAdmin : rosterAgents[0]);
        if (!actor) return;
        if (!reqFromIso || !reqToIso || reqFromIso > reqToIso) {
          showToast('Select a valid From / To date range.');
          return;
        }
        const swapTarget = reqType === 'Swap' ? rosterAgents.find((a) => getAgentKey(a) === reqSwapWithKey) : null;
        const now = getIstDateParts(new Date());
        const item = {
          id: `REQ-${Date.now().toString().slice(-5)}`,
          agentKey: getAgentKey(actor),
          agentName: actor.empName,
          type: reqType,
          fromIso: reqFromIso,
          toIso: reqToIso,
          swapWithKey: swapTarget ? getAgentKey(swapTarget) : '',
          swapWithName: swapTarget ? swapTarget.empName : '',
          reason: reqReason.trim() || `${reqType} request`,
          status: 'Pending',
          createdAt: `${now.dmy} ${now.timeStr.slice(0, 5)} IST`
        };
        setRequests((prev) => [item, ...prev]);
        setShowRequestModal(false);
        showToast(`Submitted ${reqType} request (${formatIsoToDmy(reqFromIso)}).`);
      };

      const handleApproveRequest = (req) => {
        const isos = getDatesInRange(req.fromIso, req.toIso);
        pushUndo(`Approve ${req.type} for ${req.agentName}`);
        setCells((prev) => {
          const next = JSON.parse(JSON.stringify(prev));
          if (!next[req.agentKey]) next[req.agentKey] = {};
          if (req.type === 'SL' || req.type === 'PL') {
            isos.forEach((iso) => { next[req.agentKey][iso] = req.type; });
          } else if (req.type === 'Swap' && req.swapWithKey) {
            if (!next[req.swapWithKey]) next[req.swapWithKey] = {};
            isos.forEach((iso) => {
              const aCode = next[req.agentKey][iso] || '';
              const bCode = next[req.swapWithKey][iso] || '';
              if (bCode) next[req.agentKey][iso] = bCode; else delete next[req.agentKey][iso];
              if (aCode) next[req.swapWithKey][iso] = aCode; else delete next[req.swapWithKey][iso];
            });
          }
          return next;
        });
        setRequests((prev) => prev.map((r) => r.id === req.id ? { ...r, status: 'Approved' } : r));
        showToast(`Approved ${req.type} request for ${req.agentName}.`);
      };

      const handleRejectRequest = (req) => {
        setRequests((prev) => prev.map((r) => r.id === req.id ? { ...r, status: 'Rejected' } : r));
        showToast(`Rejected ${req.type} request.`);
      };

      /* --------------------- Shared Styling Tokens --------------------- */
      const cardCls = isDark ? 'bg-slate-900/90 border-slate-800 text-slate-100' : 'bg-white/95 border-slate-200 text-slate-900';
      const inputCls = isDark ? 'bg-slate-800 border-slate-700 text-slate-100 placeholder-slate-400' : 'bg-white border-slate-300 text-slate-900 placeholder-slate-400';
      const btnSec = isDark ? 'bg-slate-800 border-slate-700 text-slate-200 hover:bg-slate-700' : 'bg-white border-slate-300 text-slate-700 hover:bg-slate-50';

      const adminTabs = [
        { id: 'Today', label: 'Today', activeCls: 'bg-indigo-600 text-white shadow-indigo-500/25 shadow-md' },
        { id: 'Roster', label: 'Roster', activeCls: 'bg-emerald-600 text-white shadow-emerald-500/25 shadow-md' },
        { id: 'TeamStats', label: 'Team Stats', activeCls: 'bg-violet-600 text-white shadow-violet-500/25 shadow-md' },
        { id: 'Daily', label: 'Daily Counts', activeCls: 'bg-sky-600 text-white shadow-sky-500/25 shadow-md' },
        { id: 'Plan', label: 'Auto-Plan', activeCls: 'bg-amber-500 text-white shadow-amber-500/25 shadow-md' },
        { id: 'Holidays', label: 'Holidays', activeCls: 'bg-purple-600 text-white shadow-purple-500/25 shadow-md' },
        { id: 'Requests', label: 'Requests', activeCls: 'bg-rose-600 text-white shadow-rose-500/25 shadow-md', badge: requests.filter((r) => r.status === 'Pending').length }
      ];

      const publishedByLabel = loggedInAdmin && loggedInAdmin.inRoster !== false ? loggedInAdmin.empName : 'Admin';

      /* =========================================================================
         9. RENDER
         ========================================================================= */
      return (
        <div className="min-h-screen flex flex-col">
          <div className="rainbow-bar w-full shrink-0" />

          {/* Calm Frosted Top Header */}
          <header className={`sticky top-0 z-30 border-b backdrop-blur-md ${isDark ? 'bg-slate-950/85 border-slate-800/80' : 'bg-white/85 border-slate-200/80'}`}>
            <div className="max-w-7xl mx-auto px-3 sm:px-5 h-14 flex items-center justify-between gap-2">
              <div className="flex items-center gap-2.5 min-w-0">
                {logoData ? (
                  <img
                    src={logoData}
                    alt="VCIP Logo"
                    onError={() => setLogoData('')}
                    className="w-8 h-8 rounded-xl object-cover border border-slate-300/40 shrink-0"
                  />
                ) : (
                  <div className="w-8 h-8 rounded-xl bg-gradient-to-br from-indigo-600 to-violet-600 text-white font-extrabold text-sm flex items-center justify-center shadow-sm shrink-0">
                    V
                  </div>
                )}
                <div className="min-w-0">
                  <div className="flex items-center gap-2">
                    <span className="text-sm sm:text-base font-extrabold tracking-tight truncate">VCIP Roster</span>
                    {isAdminUnlocked && (
                      <span className="hidden sm:inline-flex px-2 py-0.5 rounded-full bg-emerald-500/15 border border-emerald-500/35 text-emerald-700 dark:text-emerald-300 text-[10px] font-extrabold whitespace-nowrap">
                        {publishedByLabel === 'Admin' ? 'Admin Mode' : `Admin · ${publishedByLabel}`}
                      </span>
                    )}
                  </div>
                  <div className={`text-[10px] font-semibold tabular-nums flex items-center gap-1.5 ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>
                    <span className="w-1.5 h-1.5 rounded-full bg-emerald-500" />
                    <span>{istNow.timeStr} IST · {istNow.dmy}</span>
                  </div>
                </div>
              </div>

              <div className="flex items-center gap-1.5 shrink-0">
                <button
                  type="button"
                  onClick={() => setTextLg((v) => !v)}
                  title="Toggle larger accessible text size"
                  className={`px-2.5 py-1.5 rounded-xl border text-xs font-extrabold transition ${textLg ? 'bg-indigo-600 text-white border-indigo-600' : btnSec}`}
                >
                  A+
                </button>
                <button
                  type="button"
                  onClick={() => setIsDark((v) => !v)}
                  title="Switch Light / Dark theme"
                  className={`px-2.5 py-1.5 rounded-xl border text-xs font-bold transition ${btnSec}`}
                >
                  {isDark ? 'Light' : 'Dark'}
                </button>
                {appView === 'HOME' && (
                  <button type="button" onClick={handleOpenUnlock} className="px-2.5 sm:px-3 py-1.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-extrabold whitespace-nowrap transition">
                    Admin Unlock
                  </button>
                )}
                {appView === 'AGENT' && (
                  <button type="button" onClick={handleAgentSignOut} className={`px-3 py-1.5 rounded-xl border text-xs font-bold transition ${btnSec}`}>
                    Sign Out
                  </button>
                )}
                {appView === 'ADMIN' && (
                  <button type="button" onClick={handleAdminLock} className="px-3 py-1.5 rounded-xl bg-slate-900 dark:bg-slate-100 text-white dark:text-slate-900 text-xs font-extrabold transition">
                    Lock
                  </button>
                )}
              </div>
            </div>
          </header>

          {/* Main Content Area */}
          <main className={`flex-1 max-w-7xl w-full mx-auto px-3 sm:px-5 py-5 sm:py-7 ${isAdminUnlocked ? 'pb-24 md:pb-10' : 'pb-10'}`}>

            {/* ================= VIEW 1: SPLIT-HERO HOME ================= */}
            {appView === 'HOME' && (
              <div className="relative rounded-[2rem] hero-dot-grid p-4 sm:p-8 lg:p-10 overflow-hidden">
                <div className="orb-float pointer-events-none absolute -top-20 -left-16 w-64 h-64 rounded-full bg-indigo-500/20 blur-3xl" />
                <div className="orb-float-slow pointer-events-none absolute -bottom-24 -right-16 w-72 h-72 rounded-full bg-emerald-500/20 blur-3xl" />

                <div className="relative grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                  {/* Left Hero Showcase */}
                  <div className="lg:col-span-7 order-2 lg:order-1 space-y-5">
                    <div className={`inline-flex items-center gap-2 px-3 py-1 rounded-full border text-xs font-bold ${isDark ? 'bg-slate-900/70 border-slate-700 text-indigo-300' : 'bg-white/80 border-indigo-200 text-indigo-700'}`}>
                      <span className="w-2 h-2 rounded-full bg-emerald-500" />
                      <span>{istNow.greeting} · {istNow.dmy}</span>
                    </div>

                    <h1 className="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight leading-[1.05]">
                      Hey team,{' '}
                      <span className="bg-gradient-to-r from-indigo-600 via-sky-500 to-emerald-500 bg-clip-text text-transparent">
                        find your roster!
                      </span>
                    </h1>

                    <p className={`text-sm sm:text-base max-w-xl leading-relaxed ${isDark ? 'text-slate-300' : 'text-slate-600'}`}>
                      Sign in with your registered work email to view your own monthly Maker &amp; Checker schedule, exact shift dates, holidays, and leave requests privately.
                    </p>

                    {/* Live Daily Roster Breakdown */}
                    {(() => {
                      const hdHol = holidaysMap[homeDailyIso];
                      const hdDt = parseIsoUtc(homeDailyIso);
                      const isHdToday = homeDailyIso === istNow.iso;
                      const primaryRows = [
                        {
                          id: 'maker', label: 'Maker', agentsList: homeDailyGroups.maker,
                          rowCls: isDark ? 'bg-emerald-500/10 border-emerald-500/30' : 'bg-emerald-50/90 border-emerald-200',
                          dotCls: 'bg-emerald-500', textCls: isDark ? 'text-emerald-200' : 'text-emerald-900',
                          countCls: isDark ? 'bg-emerald-500/25 text-emerald-200' : 'bg-emerald-200/80 text-emerald-950',
                          chipCls: isDark ? 'bg-slate-900/80 border-emerald-500/35 text-emerald-100' : 'bg-white border-emerald-200 text-emerald-950'
                        },
                        {
                          id: 'checker', label: 'Checker', agentsList: homeDailyGroups.checker,
                          rowCls: isDark ? 'bg-amber-500/10 border-amber-500/30' : 'bg-amber-50/95 border-amber-200',
                          dotCls: 'bg-amber-500', textCls: isDark ? 'text-amber-200' : 'text-amber-900',
                          countCls: isDark ? 'bg-amber-500/25 text-amber-200' : 'bg-amber-200/80 text-amber-950',
                          chipCls: isDark ? 'bg-slate-900/80 border-amber-500/35 text-amber-100' : 'bg-white border-amber-200 text-amber-950'
                        },
                        {
                          id: 'sl', label: 'SL', sub: 'Sick', agentsList: homeDailyGroups.sl,
                          rowCls: isDark ? 'bg-red-500/10 border-red-500/35' : 'bg-red-50/95 border-red-200',
                          dotCls: 'bg-red-500', textCls: isDark ? 'text-red-200' : 'text-red-800',
                          countCls: isDark ? 'bg-red-500/25 text-red-200' : 'bg-red-200/80 text-red-900',
                          chipCls: isDark ? 'bg-slate-900/80 border-red-500/40 text-red-100' : 'bg-white border-red-200 text-red-900'
                        },
                        {
                          id: 'pl', label: 'PL', sub: 'Privilege', agentsList: homeDailyGroups.pl,
                          rowCls: isDark ? 'bg-yellow-400/10 border-yellow-400/35' : 'bg-yellow-50 border-yellow-300',
                          dotCls: 'bg-yellow-500', textCls: isDark ? 'text-yellow-200' : 'text-yellow-950',
                          countCls: isDark ? 'bg-yellow-400/25 text-yellow-100' : 'bg-yellow-200 text-yellow-950',
                          chipCls: isDark ? 'bg-slate-900/80 border-yellow-400/40 text-yellow-100' : 'bg-white border-yellow-300 text-yellow-950'
                        },
                        {
                          id: 'wo', label: 'WO', sub: 'Week Off', agentsList: homeDailyGroups.wo,
                          rowCls: isDark ? 'bg-slate-800/70 border-slate-700' : 'bg-slate-50 border-slate-200',
                          dotCls: 'bg-slate-500', textCls: isDark ? 'text-slate-200' : 'text-slate-800',
                          countCls: isDark ? 'bg-slate-700 text-slate-100' : 'bg-slate-200 text-slate-800',
                          chipCls: isDark ? 'bg-slate-900/80 border-slate-600 text-slate-100' : 'bg-white border-slate-200 text-slate-800'
                        }
                      ];
                      const extraRows = [
                        { id: 'oh', label: 'OH', agentsList: homeDailyGroups.oh, rowCls: isDark ? 'bg-fuchsia-500/10 border-fuchsia-500/30' : 'bg-fuchsia-50 border-fuchsia-200', dotCls: 'bg-fuchsia-500', textCls: isDark ? 'text-fuchsia-200' : 'text-fuchsia-900', countCls: isDark ? 'bg-fuchsia-500/25 text-fuchsia-200' : 'bg-fuchsia-200/80 text-fuchsia-950', chipCls: isDark ? 'bg-slate-900/80 border-fuchsia-500/35 text-fuchsia-100' : 'bg-white border-fuchsia-200 text-fuchsia-950' },
                        { id: 'mh', label: 'MH', agentsList: homeDailyGroups.mh, rowCls: isDark ? 'bg-purple-500/10 border-purple-500/30' : 'bg-purple-50 border-purple-200', dotCls: 'bg-purple-500', textCls: isDark ? 'text-purple-200' : 'text-purple-900', countCls: isDark ? 'bg-purple-500/25 text-purple-200' : 'bg-purple-200/80 text-purple-950', chipCls: isDark ? 'bg-slate-900/80 border-purple-500/35 text-purple-100' : 'bg-white border-purple-200 text-purple-950' },
                        { id: 'tr', label: 'TR', agentsList: homeDailyGroups.tr, rowCls: isDark ? 'bg-sky-500/10 border-sky-500/30' : 'bg-sky-50 border-sky-200', dotCls: 'bg-sky-500', textCls: isDark ? 'text-sky-200' : 'text-sky-900', countCls: isDark ? 'bg-sky-500/25 text-sky-200' : 'bg-sky-200/80 text-sky-950', chipCls: isDark ? 'bg-slate-900/80 border-sky-500/35 text-sky-100' : 'bg-white border-sky-200 text-sky-950' },
                        { id: 'hd', label: 'HD', agentsList: homeDailyGroups.hd, rowCls: isDark ? 'bg-orange-500/10 border-orange-500/30' : 'bg-orange-50 border-orange-200', dotCls: 'bg-orange-500', textCls: isDark ? 'text-orange-200' : 'text-orange-900', countCls: isDark ? 'bg-orange-500/25 text-orange-200' : 'bg-orange-200/80 text-orange-950', chipCls: isDark ? 'bg-slate-900/80 border-orange-500/35 text-orange-100' : 'bg-white border-orange-200 text-orange-950' }
                      ].filter((r) => r.agentsList.length > 0);
                      const allDisplayRows = primaryRows.concat(extraRows);

                      return (
                        <div className={`rounded-3xl border p-4 sm:p-5 space-y-3 shadow-sm backdrop-blur-sm ${isDark ? 'bg-slate-900/80 border-slate-800' : 'bg-white/90 border-slate-200'}`}>
                          <div className="flex flex-wrap items-center justify-between gap-2">
                            <div className="min-w-0">
                              <div className="flex flex-wrap items-center gap-1.5">
                                <span className="text-[10px] font-extrabold uppercase tracking-[0.18em] text-indigo-500">Daily Roster</span>
                                <span className="text-xs font-extrabold tabular-nums">
                                  {DAY_SHORT[hdDt.getUTCDay()]} · {formatIsoToDmy(homeDailyIso)}
                                </span>
                                {isHdToday && (
                                  <span className="px-1.5 py-0.5 rounded-md bg-indigo-600 text-white text-[8px] font-extrabold tracking-wide">TODAY</span>
                                )}
                                {hdHol && (
                                  <span className={`px-1.5 py-0.5 rounded-md border text-[9px] font-extrabold ${
                                    hdHol.type === 'OH'
                                      ? (isDark ? 'bg-fuchsia-500/20 text-fuchsia-200 border-fuchsia-500/40' : 'bg-fuchsia-100 text-fuchsia-900 border-fuchsia-300')
                                      : (isDark ? 'bg-purple-500/20 text-purple-200 border-purple-500/40' : 'bg-purple-100 text-purple-900 border-purple-300')
                                  }`}>
                                    {hdHol.type} · {hdHol.name}
                                  </span>
                                )}
                              </div>
                              <p className={`text-[11px] mt-0.5 ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>
                                Daily basis only — Maker, Checker, SL, PL &amp; WO by agent. Sign in for your full monthly view.{' '}
                                <span className="font-bold opacity-80">
                                  · {sheetUrl.trim()
                                    ? 'Live Sheet Sync'
                                    : (BOOT_SYNC_INFO.hasSnapshot ? `Published ${BOOT_SYNC_INFO.publishedAt}` : 'Local browser data')}
                                </span>
                              </p>
                            </div>
                            <div className="flex flex-wrap items-center gap-1 shrink-0">
                              <button
                                type="button"
                                aria-label="Refresh latest roster"
                                title={sheetUrl.trim() ? 'Fetch latest Google Sheet roster' : 'Refresh cached roster'}
                                disabled={isSyncing}
                                onClick={() => {
                                  if (sheetUrl.trim()) handleSyncSheet();
                                  else setConfirmCacheReset((v) => !v);
                                }}
                                className={`px-2 py-1 rounded-lg border text-xs font-extrabold transition ${btnSec}`}
                              >
                                {isSyncing ? '…' : '↻'}
                              </button>
                              <button
                                type="button"
                                aria-label="Previous day"
                                onClick={() => setHomeDailyIso((d) => addDaysIso(d, -1))}
                                className={`px-2.5 py-1 rounded-lg border text-xs font-bold transition ${btnSec}`}
                              >
                                ←
                              </button>
                              <button
                                type="button"
                                onClick={() => setHomeDailyIso(istNow.iso)}
                                className="px-2.5 py-1 rounded-lg bg-indigo-600 hover:bg-indigo-500 text-white text-[11px] font-extrabold transition"
                              >
                                Today
                              </button>
                              <button
                                type="button"
                                aria-label="Next day"
                                onClick={() => setHomeDailyIso((d) => addDaysIso(d, 1))}
                                className={`px-2.5 py-1 rounded-lg border text-xs font-bold transition ${btnSec}`}
                              >
                                →
                              </button>
                              <input
                                type="date"
                                aria-label="Choose date for daily roster"
                                value={homeDailyIso}
                                onChange={(e) => { if (e.target.value) setHomeDailyIso(e.target.value); }}
                                className={`px-2 py-1 rounded-lg border text-[11px] font-bold ${inputCls}`}
                              />
                            </div>
                          </div>

                          {confirmCacheReset && (
                            <div className={`rounded-2xl border px-3 py-2 flex flex-wrap items-center justify-between gap-2 text-[11px] font-semibold ${isDark ? 'bg-amber-500/15 border-amber-500/35 text-amber-200' : 'bg-amber-50 border-amber-200 text-amber-900'}`}>
                              <span>Seeing old agents or shifts on this browser? Reset to the latest published roster.</span>
                              <div className="flex items-center gap-1.5">
                                <button type="button" onClick={handleResetToPublishedDefaults} className="px-2.5 py-1 rounded-lg bg-amber-500 text-white font-extrabold">Yes, Refresh</button>
                                <button type="button" onClick={() => setConfirmCacheReset(false)} className={`px-2.5 py-1 rounded-lg border font-bold ${btnSec}`}>Cancel</button>
                              </div>
                            </div>
                          )}

                          <div className="space-y-2">
                            {allDisplayRows.map((row) => (
                              <div key={row.id} className={`rounded-2xl border px-3 py-2 flex flex-wrap sm:flex-nowrap items-start sm:items-center gap-2 ${row.rowCls}`}>
                                <div className="flex items-center gap-2 w-36 shrink-0">
                                  <span className={`w-2 h-2 rounded-full shrink-0 ${row.dotCls}`} />
                                  <span className={`text-xs font-extrabold whitespace-nowrap ${row.textCls}`}>{row.label}</span>
                                  {row.sub && <span className={`text-[9px] font-semibold opacity-65 whitespace-nowrap ${row.textCls}`}>{row.sub}</span>}
                                  <span className={`ml-auto px-1.5 py-0.5 rounded-md text-[10px] font-extrabold tabular-nums ${row.countCls}`}>
                                    {row.agentsList.length}
                                  </span>
                                </div>
                                <div className="flex flex-wrap gap-1.5 flex-1 min-w-0">
                                  {row.agentsList.length === 0 ? (
                                    <span className={`text-[11px] italic opacity-55 ${row.textCls}`}>None</span>
                                  ) : (
                                    row.agentsList.map((ag) => (
                                      <span key={getAgentKey(ag)} className={`inline-flex items-center gap-1.5 pl-1 pr-2.5 py-0.5 rounded-full border text-[11px] font-bold shadow-xs ${row.chipCls}`}>
                                        <MemberAvatar name={ag.empName} seed={getAgentKey(ag)} sizeCls="w-5 h-5 text-[8px]" />
                                        <span>{ag.empName}</span>
                                      </span>
                                    ))
                                  )}
                                </div>
                              </div>
                            ))}
                          </div>
                        </div>
                      );
                    })()}

                    {/* 3 Compact Feature Highlight Cards */}
                    <div className="grid grid-cols-1 sm:grid-cols-3 gap-3">
                      <div className={`rounded-2xl border p-3.5 ${isDark ? 'bg-indigo-500/10 border-indigo-500/25' : 'bg-indigo-50/80 border-indigo-200'}`}>
                        <div className="text-xs font-extrabold text-indigo-700 dark:text-indigo-300">Private View</div>
                        <div className={`text-[11px] mt-1 ${isDark ? 'text-slate-300' : 'text-slate-600'}`}>Your email unlocks only your own monthly shifts and dates.</div>
                      </div>
                      <div className={`rounded-2xl border p-3.5 ${isDark ? 'bg-emerald-500/10 border-emerald-500/25' : 'bg-emerald-50/80 border-emerald-200'}`}>
                        <div className="text-xs font-extrabold text-emerald-700 dark:text-emerald-300">12 Monthly Pages</div>
                        <div className={`text-[11px] mt-1 ${isDark ? 'text-slate-300' : 'text-slate-600'}`}>Calendar grid &amp; Week table across every year.</div>
                      </div>
                      <div className={`rounded-2xl border p-3.5 ${isDark ? 'bg-amber-500/10 border-amber-500/25' : 'bg-amber-50/80 border-amber-200'}`}>
                        <div className="text-xs font-extrabold text-amber-800 dark:text-amber-300">Quick Requests</div>
                        <div className={`text-[11px] mt-1 ${isDark ? 'text-slate-300' : 'text-slate-600'}`}>Send SL, PL, or swap slips in seconds.</div>
                      </div>
                    </div>
                  </div>

                  {/* Right Elevated Sign-In Card */}
                  <div className="lg:col-span-5 order-1 lg:order-2">
                    <div className={`rounded-3xl border overflow-hidden shadow-2xl backdrop-blur-md ${isDark ? 'bg-slate-900/90 border-slate-700/80' : 'bg-white/95 border-slate-200'}`}>
                      <div className="rainbow-bar w-full" />
                      <form onSubmit={handleAgentEmailLogin} className="p-6 sm:p-7 space-y-4">
                        <div>
                          <h2 className="text-xl sm:text-2xl font-extrabold tracking-tight">Sign in to Your Roster</h2>
                          <p className={`text-xs mt-1 ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>
                            Use your registered work email. You will stay logged in on this browser until you sign out.
                          </p>
                        </div>

                        <div className="space-y-1.5">
                          <label htmlFor="work-email-login" className="block text-xs font-extrabold">Work Email</label>
                          <div className="relative">
                            <span className="pointer-events-none absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400">
                              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.2" strokeLinecap="round" strokeLinejoin="round">
                                <rect width="20" height="16" x="2" y="4" rx="2" />
                                <path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7" />
                              </svg>
                            </span>
                            <input
                              id="work-email-login"
                              type="email"
                              autoComplete="email"
                              value={emailInput}
                              onChange={(e) => { setEmailInput(e.target.value); if (emailError) setEmailError(''); }}
                              placeholder="email@razorpay.com"
                              className={`w-full pl-10 pr-3.5 py-2.5 rounded-2xl border text-sm font-semibold ${inputCls}`}
                            />
                          </div>
                        </div>

                        {emailError && (
                          <div className="rounded-xl bg-red-500/10 border border-red-500/30 px-3 py-2 text-xs font-bold text-red-600 dark:text-red-300 space-y-1.5">
                            <div>{emailError}</div>
                            <button
                              type="button"
                              onClick={() => {
                                if (sheetUrl.trim()) handleSyncSheet();
                                else handleResetToPublishedDefaults();
                              }}
                              className="inline-flex items-center gap-1 text-[11px] font-extrabold underline hover:opacity-80"
                            >
                              ↻ Refresh cached roster &amp; try again
                            </button>
                          </div>
                        )}

                        <button
                          type="submit"
                          className="w-full py-3 rounded-2xl bg-gradient-to-r from-indigo-600 to-sky-600 hover:brightness-110 text-white text-sm font-extrabold shadow-lg shadow-indigo-500/25 transition hover:-translate-y-0.5"
                        >
                          View My Roster →
                        </button>

                        <div className={`pt-4 border-t flex items-center justify-between text-xs ${isDark ? 'border-slate-800 text-slate-400' : 'border-slate-100 text-slate-500'}`}>
                          <span>Managing the team?</span>
                          <button type="button" onClick={handleOpenUnlock} className="font-extrabold text-indigo-600 dark:text-indigo-400 hover:underline">
                            Admin Unlock →
                          </button>
                        </div>
                      </form>
                    </div>
                  </div>
                </div>
              </div>
            )}

            {/* ================= VIEW 2: PRIVATE PERSONAL AGENT VIEW ================= */}
            {appView === 'AGENT' && loggedInAgent && (() => {
              const agKey = getAgentKey(loggedInAgent);
              const agCells = cells[agKey] || {};
              const agMonthStats = calcAgentStatsForDates(cells, agKey, selectedMonthIsos);
              const agYearStats = calcAgentStatsForDates(cells, agKey, selectedYearAllIsos);
              const myRequests = requests.filter((r) => r.agentKey === agKey);
              const monthSummaryRows = MONTH_SHORT.map((mn, idx) => {
                const mIso = `${selectedYear}-${pad2(idx + 1)}`;
                return { label: `${mn} ${selectedYear}`, mIso, stats: calcAgentStatsForDates(cells, agKey, getMonthIsos(mIso)) };
              });
              const metricCards = [
                { label: 'HC', val: agMonthStats.hc, yr: agYearStats.hc, box: isDark ? 'bg-indigo-500/15 border-indigo-500/30 text-indigo-200' : 'bg-indigo-50 border-indigo-200 text-indigo-900' },
                { label: 'Maker', val: agMonthStats.maker, yr: agYearStats.maker, box: isDark ? 'bg-emerald-500/15 border-emerald-500/30 text-emerald-200' : 'bg-emerald-50 border-emerald-200 text-emerald-900' },
                { label: 'Checker', val: agMonthStats.checker, yr: agYearStats.checker, box: isDark ? 'bg-amber-500/15 border-amber-500/30 text-amber-200' : 'bg-amber-50 border-amber-200 text-amber-900' },
                { label: 'WO', val: agMonthStats.wo, yr: agYearStats.wo, box: isDark ? 'bg-slate-800 border-slate-700 text-slate-200' : 'bg-slate-100 border-slate-200 text-slate-800' },
                { label: 'SL', val: agMonthStats.sl, yr: agYearStats.sl, box: isDark ? 'bg-red-500/20 border-red-500/40 text-red-200' : 'bg-red-50 border-red-200 text-red-900' },
                { label: 'PL', val: agMonthStats.pl, yr: agYearStats.pl, box: isDark ? 'bg-yellow-400/20 border-yellow-400/40 text-yellow-200' : 'bg-yellow-100 border-yellow-300 text-yellow-950' },
                { label: 'HD', val: agMonthStats.hd, yr: agYearStats.hd, box: isDark ? 'bg-orange-500/15 border-orange-500/30 text-orange-200' : 'bg-orange-50 border-orange-200 text-orange-900' },
                { label: 'MH', val: agMonthStats.mh, yr: agYearStats.mh, box: isDark ? 'bg-purple-500/15 border-purple-500/30 text-purple-200' : 'bg-purple-50 border-purple-200 text-purple-900' },
                { label: 'OH', val: agMonthStats.oh, yr: agYearStats.oh, box: isDark ? 'bg-fuchsia-500/15 border-fuchsia-500/30 text-fuchsia-200' : 'bg-fuchsia-50 border-fuchsia-200 text-fuchsia-900' },
                { label: 'Training', val: agMonthStats.tr, yr: agYearStats.tr, box: isDark ? 'bg-sky-500/15 border-sky-500/30 text-sky-200' : 'bg-sky-50 border-sky-200 text-sky-900' }
              ];

              return (
                <div className="space-y-5">
                  <div className={`rounded-3xl border p-5 flex flex-wrap items-center justify-between gap-4 shadow-sm ${cardCls}`}>
                    <div className="flex items-center gap-3.5">
                      <MemberAvatar name={loggedInAgent.empName} seed={agKey} sizeCls="w-12 h-12 text-sm" />
                      <div>
                        <div className="text-[10px] font-extrabold uppercase tracking-[0.2em] text-indigo-500">My Personal Roster</div>
                        <h1 className="text-xl sm:text-2xl font-extrabold">{loggedInAgent.empName}</h1>
                        <div className={`text-xs ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>{loggedInAgent.empId} · {loggedInAgent.email}</div>
                      </div>
                    </div>
                    <div className="flex flex-wrap items-center gap-2">
                      <button type="button" onClick={() => openRequestModal('SL')} className="px-4 py-2 rounded-xl bg-gradient-to-r from-rose-600 to-amber-500 hover:brightness-110 text-white text-xs font-extrabold shadow-sm">
                        + Request Leave / Swap
                      </button>
                      <button type="button" onClick={handleAgentSignOut} className={`px-3.5 py-2 rounded-xl border text-xs font-bold ${btnSec}`}>
                        Sign Out
                      </button>
                    </div>
                  </div>

                  <WeekStripBar
                    weekStartIso={rosterWeekStartIso}
                    todayIso={istNow.iso}
                    onPrevWeek={() => setRosterWeekStartIso((d) => addDaysIso(d, -7))}
                    onThisWeek={() => setRosterWeekStartIso(getMondayIso(istNow.iso))}
                    onNextWeek={() => setRosterWeekStartIso((d) => addDaysIso(d, 7))}
                    viewerCells={agCells}
                  />

                  <MonthlyPagesBar selectedMonthIso={selectedMonthIso} onChangeMonthIso={setSelectedMonthIso} isDark={isDark} />

                  <div className="grid grid-cols-2 sm:grid-cols-5 lg:grid-cols-10 gap-2">
                    {metricCards.map((c) => (
                      <div key={c.label} className={`rounded-2xl border p-2.5 text-center ${c.box}`}>
                        <div className="text-[10px] font-bold opacity-80">{c.label}</div>
                        <div className="text-lg font-extrabold tabular-nums mt-0.5">{c.val}</div>
                        <div className="text-[9px] font-semibold opacity-65">Yr: {c.yr}</div>
                      </div>
                    ))}
                  </div>

                  <div className="flex flex-wrap gap-1.5">
                    {[
                      { id: 'schedule', label: 'Daily Schedule' },
                      { id: 'summary', label: '12-Month Summary' },
                      { id: 'dates', label: 'Exact Dates' },
                      { id: 'requests', label: `My Requests (${myRequests.length})` }
                    ].map((t) => (
                      <button
                        key={t.id}
                        type="button"
                        onClick={() => setAgentSubTab(t.id)}
                        className={`px-3.5 py-2 rounded-xl text-xs font-extrabold transition ${agentSubTab === t.id ? 'bg-indigo-600 text-white shadow-sm' : btnSec + ' border'}`}
                      >
                        {t.label}
                      </button>
                    ))}
                  </div>

                  {agentSubTab === 'schedule' && (
                    <AgentDailySchedulePanel
                      monthLabel={selectedMonthLabel}
                      monthIsos={selectedMonthIsos}
                      monthWeeks={selectedMonthWeeks}
                      agentCells={agCells}
                      todayIso={istNow.iso}
                      holidaysMap={holidaysMap}
                      filter={agentScheduleFilter}
                      onChangeFilter={setAgentScheduleFilter}
                      viewMode={agentScheduleView}
                      onChangeViewMode={setAgentScheduleView}
                      isDark={isDark}
                    />
                  )}

                  {agentSubTab === 'summary' && (
                    <div className={`rounded-3xl border overflow-hidden shadow-sm ${cardCls}`}>
                      <div className="px-5 py-4 border-b border-slate-200 dark:border-slate-800">
                        <h3 className="text-base sm:text-lg font-extrabold">{selectedYear} — 12-Month Summary</h3>
                      </div>
                      <div className="overflow-x-auto nice-scroll">
                        <table className="w-full min-w-[700px] text-xs text-left">
                          <thead>
                            <tr className={`border-b text-[10px] font-extrabold uppercase ${isDark ? 'bg-slate-800/70 border-slate-700 text-slate-300' : 'bg-slate-50 border-slate-200 text-slate-500'}`}>
                              <th className="py-2.5 px-4">Month</th>
                              <th className="py-2.5 px-2 text-center">HC</th>
                              <th className="py-2.5 px-2 text-center text-emerald-500">Maker</th>
                              <th className="py-2.5 px-2 text-center text-amber-500">Checker</th>
                              <th className="py-2.5 px-2 text-center text-indigo-500">M+C</th>
                              <th className="py-2.5 px-2 text-center">WO (S/U)</th>
                              <th className="py-2.5 px-2 text-center text-red-500">SL</th>
                              <th className="py-2.5 px-2 text-center text-yellow-600 dark:text-yellow-300">PL</th>
                              <th className="py-2.5 px-2 text-center">HD</th>
                              <th className="py-2.5 px-2 text-center">MH</th>
                              <th className="py-2.5 px-2 text-center">OH</th>
                              <th className="py-2.5 px-2 text-center">TR</th>
                            </tr>
                          </thead>
                          <tbody className="divide-y divide-slate-200/70 dark:divide-slate-800">
                            {monthSummaryRows.map((r) => (
                              <tr key={r.mIso} onClick={() => setSelectedMonthIso(r.mIso)} className={`cursor-pointer ${r.mIso === selectedMonthIso ? (isDark ? 'bg-indigo-500/15' : 'bg-indigo-50') : (isDark ? 'hover:bg-slate-800/50' : 'hover:bg-slate-50')}`}>
                                <td className="py-2.5 px-4 font-extrabold">{r.label}</td>
                                <td className="py-2.5 px-2 text-center font-bold tabular-nums">{r.stats.hc}</td>
                                <td className="py-2.5 px-2 text-center font-bold text-emerald-600 dark:text-emerald-300 tabular-nums">{r.stats.maker}</td>
                                <td className="py-2.5 px-2 text-center font-bold text-amber-600 dark:text-amber-300 tabular-nums">{r.stats.checker}</td>
                                <td className="py-2.5 px-2 text-center font-extrabold text-indigo-600 dark:text-indigo-300 tabular-nums">{r.stats.mcTotal}</td>
                                <td className="py-2.5 px-2 text-center font-bold tabular-nums">{r.stats.wo} ({r.stats.satWo}S/{r.stats.sunWo}U)</td>
                                <td className="py-2.5 px-2 text-center font-bold text-red-600 dark:text-red-300 tabular-nums">{r.stats.sl}</td>
                                <td className="py-2.5 px-2 text-center font-bold text-yellow-700 dark:text-yellow-300 tabular-nums">{r.stats.pl}</td>
                                <td className="py-2.5 px-2 text-center tabular-nums">{r.stats.hd}</td>
                                <td className="py-2.5 px-2 text-center tabular-nums">{r.stats.mh}</td>
                                <td className="py-2.5 px-2 text-center tabular-nums">{r.stats.oh}</td>
                                <td className="py-2.5 px-2 text-center tabular-nums">{r.stats.tr}</td>
                              </tr>
                            ))}
                          </tbody>
                          <tfoot>
                            <tr className={`border-t font-extrabold ${isDark ? 'bg-slate-800/80 border-slate-700' : 'bg-slate-100 border-slate-200'}`}>
                              <td className="py-2.5 px-4">Year Total</td>
                              <td className="py-2.5 px-2 text-center">{agYearStats.hc}</td>
                              <td className="py-2.5 px-2 text-center text-emerald-600 dark:text-emerald-300">{agYearStats.maker}</td>
                              <td className="py-2.5 px-2 text-center text-amber-600 dark:text-amber-300">{agYearStats.checker}</td>
                              <td className="py-2.5 px-2 text-center text-indigo-600 dark:text-indigo-300">{agYearStats.mcTotal}</td>
                              <td className="py-2.5 px-2 text-center">{agYearStats.wo} ({agYearStats.satWo}S/{agYearStats.sunWo}U)</td>
                              <td className="py-2.5 px-2 text-center text-red-600 dark:text-red-300">{agYearStats.sl}</td>
                              <td className="py-2.5 px-2 text-center text-yellow-700 dark:text-yellow-300">{agYearStats.pl}</td>
                              <td className="py-2.5 px-2 text-center">{agYearStats.hd}</td>
                              <td className="py-2.5 px-2 text-center">{agYearStats.mh}</td>
                              <td className="py-2.5 px-2 text-center">{agYearStats.oh}</td>
                              <td className="py-2.5 px-2 text-center">{agYearStats.tr}</td>
                            </tr>
                          </tfoot>
                        </table>
                      </div>
                    </div>
                  )}

                  {agentSubTab === 'dates' && (
                    <div className={`rounded-3xl border p-5 shadow-sm ${cardCls}`}>
                      <AgentDateOnlyPanel
                        agent={loggedInAgent}
                        cells={cells}
                        monthLabel={selectedMonthLabel}
                        monthIsos={selectedMonthIsos}
                        yearIsos={selectedYearAllIsos}
                        year={selectedYear}
                        isDark={isDark}
                      />
                    </div>
                  )}

                  {agentSubTab === 'requests' && (
                    <div className={`rounded-3xl border p-5 space-y-4 shadow-sm ${cardCls}`}>
                      <div className="flex flex-wrap items-center justify-between gap-2">
                        <h3 className="text-base font-extrabold">My Leave &amp; Swap Requests</h3>
                        <div className="flex gap-1.5">
                          <button type="button" onClick={() => openRequestModal('SL')} className="px-3 py-1.5 rounded-xl bg-red-600 text-white text-xs font-extrabold">+ SL Request</button>
                          <button type="button" onClick={() => openRequestModal('PL')} className="px-3 py-1.5 rounded-xl bg-yellow-400 text-yellow-950 text-xs font-extrabold">+ PL Request</button>
                          <button type="button" onClick={() => openRequestModal('Swap')} className="px-3 py-1.5 rounded-xl bg-indigo-600 text-white text-xs font-extrabold">+ Swap</button>
                        </div>
                      </div>
                      {myRequests.length === 0 ? (
                        <div className="text-xs opacity-60 py-6 text-center">No requests submitted yet.</div>
                      ) : (
                        <div className="space-y-2">
                          {myRequests.map((r) => (
                            <div key={r.id} className={`rounded-2xl border p-3.5 flex flex-wrap items-center justify-between gap-2 text-xs ${isDark ? 'bg-slate-950/50 border-slate-800' : 'bg-slate-50 border-slate-200'}`}>
                              <div>
                                <div className="flex items-center gap-2 font-extrabold">
                                  <span className={`px-2 py-0.5 rounded-full border text-[10px] ${
                                    r.type === 'SL' ? 'bg-red-100 text-red-800 border-red-300' : r.type === 'PL' ? 'bg-yellow-200 text-yellow-950 border-yellow-400' : 'bg-indigo-100 text-indigo-800 border-indigo-300'
                                  }`}>{r.type}</span>
                                  <span>{formatIsoToDmy(r.fromIso)} – {formatIsoToDmy(r.toIso)}</span>
                                </div>
                                <div className="opacity-75 mt-1">{r.reason}</div>
                              </div>
                              <span className={`px-2.5 py-1 rounded-full text-[10px] font-extrabold ${
                                r.status === 'Approved' ? 'bg-emerald-500/20 text-emerald-600 dark:text-emerald-300' : r.status === 'Rejected' ? 'bg-red-500/20 text-red-600 dark:text-red-300' : 'bg-amber-500/20 text-amber-700 dark:text-amber-300'
                              }`}>{r.status}</span>
                            </div>
                          ))}
                        </div>
                      )}
                    </div>
                  )}
                </div>
              );
            })()}

            {/* ================= VIEW 3: ADMIN DASHBOARD ================= */}
            {appView === 'ADMIN' && (
              <div className="space-y-5">
                {/* Admin Action Bar + Tabs */}
                <div className={`rounded-3xl border p-3 sm:p-4 space-y-3 shadow-sm ${cardCls}`}>
                  <div className="flex flex-wrap items-center justify-between gap-2">
                    <div className="flex flex-wrap items-center gap-2">
                      <button type="button" onClick={() => openAddShiftsModal('bulk')} className="px-3.5 py-2 rounded-xl bg-gradient-to-r from-indigo-600 to-violet-600 hover:brightness-110 text-white text-xs font-extrabold shadow-sm">
                        + Add Shifts
                      </button>
                      {undoStack.length > 0 && (
                        <button type="button" onClick={handleUndo} className="px-3 py-2 rounded-xl bg-rose-500/15 border border-rose-500/35 text-rose-600 dark:text-rose-300 text-xs font-extrabold">
                          ↩ Undo ({undoStack.length})
                        </button>
                      )}
                      <div className="relative">
                        <button type="button" onClick={() => setShowMoreMenu((v) => !v)} className={`px-3 py-2 rounded-xl border text-xs font-bold ${btnSec}`}>
                          More ▾
                        </button>
                        {showMoreMenu && (
                          <div className={`absolute left-0 mt-1.5 w-56 rounded-2xl border shadow-2xl p-1.5 z-40 ${isDark ? 'bg-slate-900 border-slate-700' : 'bg-white border-slate-200'}`}>
                            {[
                              { label: 'Publish to Team (GitHub)', action: () => { setPublishError(''); setShowPublishModal(true); } },
                              { label: 'Sheet Sync & Paste', action: () => { setDataModalTab('sheet'); setShowDataModal(true); } },
                              { label: 'Holidays (MH / OH)', action: () => setActiveTab('Holidays') },
                              { label: `Team & Admins (${agents.length})`, action: () => setShowMembersModal(true) },
                              { label: 'Change Passcode', action: () => { setNewPassInput(sharedPasscode); setShowPasscodeModal(true); } },
                              { label: 'Dashboard Logo', action: () => { setLogoUrlDraft(logoData); setLogoModalOpen(true); } },
                              { label: 'Download Month CSV', action: handleExportMonthCsv },
                              { label: 'Copy Month TSV Template', action: handleCopyMonthTemplate }
                            ].map((it) => (
                              <button
                                key={it.label}
                                type="button"
                                onClick={() => { setShowMoreMenu(false); it.action(); }}
                                className={`w-full text-left px-3 py-2 rounded-xl text-xs font-bold transition ${isDark ? 'hover:bg-slate-800 text-slate-200' : 'hover:bg-slate-100 text-slate-800'}`}
                              >
                                {it.label}
                              </button>
                            ))}
                          </div>
                        )}
                      </div>
                    </div>
                    <div className={`text-[11px] font-semibold ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>
                      {rosterAgents.length} Roster Agents · Synced: <strong className={isDark ? 'text-slate-200' : 'text-slate-700'}>{lastSyncStr}</strong>
                    </div>
                  </div>

                  <div className="flex flex-wrap gap-1.5">
                    {adminTabs.map((t) => (
                      <button
                        key={t.id}
                        type="button"
                        onClick={() => setActiveTab(t.id)}
                        className={`px-3.5 py-2 rounded-xl text-xs font-extrabold inline-flex items-center gap-1.5 transition ${
                          activeTab === t.id ? t.activeCls : (isDark ? 'bg-slate-800/70 text-slate-300 hover:bg-slate-800' : 'bg-slate-100 text-slate-600 hover:bg-slate-200/80')
                        }`}
                      >
                        <span>{t.label}</span>
                        {t.badge > 0 && (
                          <span className="px-1.5 py-0.5 rounded-full bg-white/25 text-[10px] leading-none">{t.badge}</span>
                        )}
                      </button>
                    ))}
                  </div>
                </div>

                {/* -------------------- TAB 1: TODAY -------------------- */}
                {activeTab === 'Today' && (
                  <div className="space-y-4">
                    <div className="flex flex-wrap gap-2">
                      {[
                        { label: '+ Add Shifts', cls: 'bg-indigo-500/15 border-indigo-500/30 text-indigo-700 dark:text-indigo-300', act: () => openAddShiftsModal('bulk') },
                        { label: 'Paste Sheet', cls: 'bg-emerald-500/15 border-emerald-500/30 text-emerald-700 dark:text-emerald-300', act: () => openAddShiftsModal('paste') },
                        { label: isSyncing ? 'Syncing…' : 'Sync Sheet', cls: 'bg-sky-500/15 border-sky-500/30 text-sky-700 dark:text-sky-300', act: () => handleSyncSheet() },
                        { label: 'Auto-Plan', cls: 'bg-amber-500/15 border-amber-500/30 text-amber-800 dark:text-amber-300', act: () => setActiveTab('Plan') },
                        { label: 'Holidays (MH/OH)', cls: 'bg-purple-500/15 border-purple-500/30 text-purple-700 dark:text-purple-300', act: () => setActiveTab('Holidays') },
                        { label: '+ SL Request', cls: 'bg-red-500/15 border-red-500/30 text-red-700 dark:text-red-300', act: () => openRequestModal('SL') },
                        { label: 'Team & Admins', cls: 'bg-violet-500/15 border-violet-500/30 text-violet-700 dark:text-violet-300', act: () => setShowMembersModal(true) }
                      ].map((q) => (
                        <button key={q.label} type="button" onClick={q.act} className={`px-3 py-1.5 rounded-xl border text-xs font-extrabold transition hover:brightness-95 ${q.cls}`}>
                          {q.label}
                        </button>
                      ))}
                    </div>

                    {!sheetUrl.trim() && !syncBannerDismissed && (
                      <div className={`rounded-2xl border px-4 py-3 flex flex-wrap items-center justify-between gap-3 text-xs ${isDark ? 'bg-indigo-500/10 border-indigo-500/35 text-indigo-100' : 'bg-indigo-50/90 border-indigo-200 text-indigo-950'}`}>
                        <div className="min-w-0 flex-1">
                          <div className="font-extrabold">Local edits aren’t shared with teammates yet</div>
                          <div className="text-[11px] opacity-80 mt-0.5">
                            Pasting or editing shifts only saves on <strong>this browser</strong>. Click <strong>Publish to Team</strong> to embed your exact roster &amp; emails into GitHub Pages, or connect a published Google Sheet CSV.
                          </div>
                        </div>
                        <div className="flex flex-wrap items-center gap-1.5 shrink-0">
                          <button type="button" onClick={() => { setPublishError(''); setShowPublishModal(true); }} className="px-3 py-1.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-extrabold">
                            Publish to Team
                          </button>
                          <button type="button" onClick={() => { setDataModalTab('sheet'); setShowDataModal(true); }} className={`px-3 py-1.5 rounded-xl border font-bold ${btnSec}`}>
                            Link Google Sheet
                          </button>
                          <button type="button" aria-label="Dismiss notice" onClick={() => setSyncBannerDismissed(true)} className="px-2 py-1 text-xs font-extrabold opacity-60 hover:opacity-100">×</button>
                        </div>
                      </div>
                    )}

                    <div className="grid grid-cols-1 lg:grid-cols-12 gap-4">
                      {/* Left: Today's Briefing */}
                      <div className={`lg:col-span-5 rounded-3xl border p-5 space-y-4 shadow-sm ${cardCls}`}>
                        <div className="flex items-start justify-between gap-2">
                          <div>
                            <div className="inline-flex items-center gap-1.5 text-[10px] font-extrabold uppercase tracking-[0.2em] text-emerald-500">
                              <span className="w-1.5 h-1.5 rounded-full bg-emerald-500" />
                              <span>{briefingDateIso === istNow.iso ? 'Live Today' : 'Selected Day'}</span>
                            </div>
                            <h2 className="text-xl sm:text-2xl font-extrabold mt-0.5">Today’s Briefing</h2>
                            <p className={`text-xs ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>
                              {DAY_SHORT[parseIsoUtc(briefingDateIso).getUTCDay()]}, {formatIsoToDmy(briefingDateIso)} · {rosterAgents.length} Roster Agents
                            </p>
                          </div>
                          <div className="flex items-center gap-1">
                            <button type="button" onClick={() => setBriefingDateIso((d) => addDaysIso(d, -1))} className={`px-2 py-1 rounded-lg border text-xs font-bold ${btnSec}`}>←</button>
                            <button type="button" onClick={() => setBriefingDateIso(istNow.iso)} className="px-2.5 py-1 rounded-lg bg-indigo-600 text-white text-[11px] font-extrabold">Today</button>
                            <button type="button" onClick={() => setBriefingDateIso((d) => addDaysIso(d, 1))} className={`px-2 py-1 rounded-lg border text-xs font-bold ${btnSec}`}>→</button>
                          </div>
                        </div>

                        <div className="grid grid-cols-2 sm:grid-cols-3 gap-2.5">
                          <div className={`rounded-2xl border p-3 ${isDark ? 'bg-indigo-500/10 border-indigo-500/30' : 'bg-indigo-50/70 border-indigo-200'}`}>
                            <div className="text-[10px] font-extrabold uppercase text-indigo-600 dark:text-indigo-300">Working HC</div>
                            <div className="text-2xl font-extrabold tabular-nums mt-1">{briefingStats.hc}</div>
                            <div className="text-[10px] opacity-70">Min HC: {planMinHc}</div>
                          </div>
                          <div className={`rounded-2xl border p-3 ${isDark ? 'bg-emerald-500/10 border-emerald-500/30' : 'bg-emerald-50/80 border-emerald-200'}`}>
                            <div className="text-[10px] font-extrabold uppercase text-emerald-600 dark:text-emerald-300">Makers</div>
                            <div className="text-2xl font-extrabold tabular-nums mt-1 text-emerald-600 dark:text-emerald-300">{briefingStats.maker}</div>
                            <div className="text-[10px] opacity-70">M / P shifts</div>
                          </div>
                          <div className={`rounded-2xl border p-3 ${isDark ? 'bg-amber-500/10 border-amber-500/30' : 'bg-amber-50/90 border-amber-200'}`}>
                            <div className="text-[10px] font-extrabold uppercase text-amber-700 dark:text-amber-300">Checkers</div>
                            <div className="text-2xl font-extrabold tabular-nums mt-1 text-amber-600 dark:text-amber-300">{briefingStats.checker}</div>
                            <div className="text-[10px] opacity-70">C shifts</div>
                          </div>
                          <div className={`rounded-2xl border p-3 ${isDark ? 'bg-slate-800/80 border-slate-700' : 'bg-slate-50 border-slate-200'}`}>
                            <div className="text-[10px] font-extrabold uppercase opacity-75">Week Off</div>
                            <div className="text-2xl font-extrabold tabular-nums mt-1">{briefingStats.wo}</div>
                            <div className="text-[10px] opacity-70">Scheduled off</div>
                          </div>
                          <div className={`rounded-2xl border p-3 ${isDark ? 'bg-red-500/10 border-red-500/35' : 'bg-red-50/90 border-red-200'}`}>
                            <div className="text-[10px] font-extrabold uppercase text-red-600 dark:text-red-300">Sick Leave</div>
                            <div className="text-2xl font-extrabold tabular-nums mt-1 text-red-600 dark:text-red-300">{briefingStats.sl}</div>
                            <div className="text-[10px] opacity-70">SL (Red)</div>
                          </div>
                          <div className={`rounded-2xl border p-3 ${isDark ? 'bg-yellow-400/10 border-yellow-400/35' : 'bg-yellow-50 border-yellow-300'}`}>
                            <div className="text-[10px] font-extrabold uppercase text-yellow-800 dark:text-yellow-300">PL / Hol</div>
                            <div className="text-2xl font-extrabold tabular-nums mt-1">{briefingStats.pl + briefingStats.mh + briefingStats.oh}</div>
                            <div className="text-[10px] opacity-70">PL:{briefingStats.pl} MH:{briefingStats.mh} OH:{briefingStats.oh}</div>
                          </div>
                        </div>

                        {holidaysMap[briefingDateIso] && (
                          <div className={`rounded-2xl border p-3 flex flex-wrap items-center justify-between gap-2 text-xs ${
                            holidaysMap[briefingDateIso].type === 'OH'
                              ? (isDark ? 'bg-fuchsia-500/15 border-fuchsia-500/35 text-fuchsia-200' : 'bg-fuchsia-50 border-fuchsia-200 text-fuchsia-950')
                              : (isDark ? 'bg-purple-500/15 border-purple-500/35 text-purple-200' : 'bg-purple-50 border-purple-200 text-purple-950')
                          }`}>
                            <div>
                              <div className="font-extrabold">
                                {holidaysMap[briefingDateIso].type === 'OH' ? 'Optional Holiday (OH)' : 'Mandatory Holiday (MH)'}: {holidaysMap[briefingDateIso].name}
                              </div>
                              <div className="text-[11px] opacity-80">Assign working staff or holiday off.</div>
                            </div>
                            <button type="button" onClick={() => handleOpenHolidaySchedule(holidaysMap[briefingDateIso])} className="px-3 py-1.5 rounded-xl bg-purple-600 hover:bg-purple-500 text-white text-[11px] font-extrabold">
                              Schedule Agents
                            </button>
                          </div>
                        )}

                        <div className="flex items-center justify-between pt-2 border-t border-slate-200/70 dark:border-slate-800 text-xs font-extrabold">
                          <button type="button" onClick={() => { setRosterWeekStartIso(getMondayIso(briefingDateIso)); setActiveTab('Roster'); }} className="text-emerald-600 dark:text-emerald-400 hover:underline">
                            Edit Day in Roster →
                          </button>
                          <button type="button" onClick={() => setActiveTab('Plan')} className="text-indigo-600 dark:text-indigo-400 hover:underline">
                            Plan Next Weeks →
                          </button>
                        </div>
                      </div>

                      {/* Right: Week / Month Summary */}
                      <div className={`lg:col-span-7 rounded-3xl border p-5 space-y-3 shadow-sm ${cardCls}`}>
                        <div className="flex flex-wrap items-center justify-between gap-2">
                          <div>
                            <h2 className="text-base sm:text-lg font-extrabold">
                              {overviewMode === 'week'
                                ? `Week Summary (${formatIsoToShortDmy(overviewWeekStartIso)} – ${formatIsoToShortDmy(addDaysIso(overviewWeekStartIso, 6))})`
                                : `Month Summary — ${formatMonthLabel(overviewMonthIso)}`}
                            </h2>
                            <p className={`text-[11px] ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>Click any day row to inspect its daily count on the left.</p>
                          </div>
                          <div className="flex items-center gap-1.5">
                            <div className={`inline-flex p-0.5 rounded-xl border ${isDark ? 'bg-slate-950/60 border-slate-800' : 'bg-slate-100 border-slate-200'}`}>
                              <button type="button" onClick={() => setOverviewMode('week')} className={`px-2.5 py-1 rounded-lg text-[11px] font-bold ${overviewMode === 'week' ? 'bg-indigo-600 text-white' : ''}`}>Week</button>
                              <button type="button" onClick={() => setOverviewMode('month')} className={`px-2.5 py-1 rounded-lg text-[11px] font-bold ${overviewMode === 'month' ? 'bg-indigo-600 text-white' : ''}`}>Month</button>
                            </div>
                            <button
                              type="button"
                              onClick={() => {
                                if (overviewMode === 'week') setOverviewWeekStartIso((d) => addDaysIso(d, -7));
                                else {
                                  const dt = parseIsoUtc(`${overviewMonthIso}-01`);
                                  dt.setUTCMonth(dt.getUTCMonth() - 1);
                                  setOverviewMonthIso(`${dt.getUTCFullYear()}-${pad2(dt.getUTCMonth() + 1)}`);
                                }
                              }}
                              className={`px-2 py-1 rounded-lg border text-xs font-bold ${btnSec}`}
                            >←</button>
                            <button
                              type="button"
                              onClick={() => {
                                if (overviewMode === 'week') setOverviewWeekStartIso((d) => addDaysIso(d, 7));
                                else {
                                  const dt = parseIsoUtc(`${overviewMonthIso}-01`);
                                  dt.setUTCMonth(dt.getUTCMonth() + 1);
                                  setOverviewMonthIso(`${dt.getUTCFullYear()}-${pad2(dt.getUTCMonth() + 1)}`);
                                }
                              }}
                              className={`px-2 py-1 rounded-lg border text-xs font-bold ${btnSec}`}
                            >→</button>
                          </div>
                        </div>

                        <div className="overflow-x-auto nice-scroll max-h-[380px]">
                          <table className="w-full min-w-[540px] text-xs text-left">
                            <thead className="sticky top-0 z-10">
                              <tr className={`border-b text-[10px] font-extrabold uppercase ${isDark ? 'bg-slate-800 border-slate-700 text-slate-300' : 'bg-slate-50 border-slate-200 text-slate-500'}`}>
                                <th className="py-2 px-3">Day &amp; Date</th>
                                <th className="py-2 px-2 text-center text-indigo-500">HC</th>
                                <th className="py-2 px-2 text-center text-emerald-500">Maker</th>
                                <th className="py-2 px-2 text-center text-amber-500">Checker</th>
                                <th className="py-2 px-2 text-center">WO</th>
                                <th className="py-2 px-2 text-center text-red-500">SL</th>
                                <th className="py-2 px-2 text-center text-yellow-600 dark:text-yellow-300">PL</th>
                                <th className="py-2 px-2 text-center">HD</th>
                                <th className="py-2 px-2 text-center">MH</th>
                                <th className="py-2 px-2 text-center">OH</th>
                              </tr>
                            </thead>
                            <tbody className="divide-y divide-slate-200/70 dark:divide-slate-800">
                              {overviewDayRows.map((row) => {
                                const isToday = row.iso === istNow.iso;
                                const isSelected = row.iso === briefingDateIso;
                                const isWknd = row.dt.getUTCDay() === 0 || row.dt.getUTCDay() === 6;
                                const hol = holidaysMap[row.iso];
                                const lowHc = row.stats.hc > 0 && row.stats.hc < planMinHc;
                                return (
                                  <tr
                                    key={row.iso}
                                    onClick={() => setBriefingDateIso(row.iso)}
                                    className={`cursor-pointer transition ${
                                      isSelected
                                        ? (isDark ? 'bg-indigo-500/20' : 'bg-indigo-50')
                                        : (isDark ? 'hover:bg-slate-800/50' : 'hover:bg-slate-50')
                                    }`}
                                  >
                                    <td className="py-2 px-3 font-bold whitespace-nowrap">
                                      <span className={isWknd ? 'text-rose-500' : ''}>{DAY_SHORT[row.dt.getUTCDay()]}, {formatIsoToDmy(row.iso)}</span>
                                      {isToday && <span className="ml-1.5 px-1.5 py-0.5 rounded bg-indigo-600 text-white text-[8px] font-extrabold">TODAY</span>}
                                      {hol && (
                                        <span className={`ml-1.5 px-1.5 py-0.5 rounded text-[8px] font-extrabold border ${
                                          hol.type === 'OH' ? 'bg-fuchsia-500/20 text-fuchsia-600 dark:text-fuchsia-300 border-fuchsia-400/40' : 'bg-purple-500/20 text-purple-600 dark:text-purple-300 border-purple-400/40'
                                        }`}>{hol.type}</span>
                                      )}
                                    </td>
                                    <td className={`py-2 px-2 text-center font-extrabold tabular-nums ${lowHc ? 'text-red-500' : 'text-indigo-500'}`}>{row.stats.hc}</td>
                                    <td className="py-2 px-2 text-center font-bold text-emerald-600 dark:text-emerald-300 tabular-nums">{row.stats.maker}</td>
                                    <td className="py-2 px-2 text-center font-bold text-amber-600 dark:text-amber-300 tabular-nums">{row.stats.checker}</td>
                                    <td className="py-2 px-2 text-center font-bold tabular-nums">{row.stats.wo}</td>
                                    <td className="py-2 px-2 text-center font-bold text-red-600 dark:text-red-300 tabular-nums">{row.stats.sl}</td>
                                    <td className="py-2 px-2 text-center font-bold text-yellow-700 dark:text-yellow-300 tabular-nums">{row.stats.pl}</td>
                                    <td className="py-2 px-2 text-center tabular-nums">{row.stats.hd}</td>
                                    <td className="py-2 px-2 text-center tabular-nums">{row.stats.mh}</td>
                                    <td className="py-2 px-2 text-center tabular-nums">{row.stats.oh}</td>
                                  </tr>
                                );
                              })}
                            </tbody>
                            <tfoot>
                              <tr className={`border-t font-extrabold ${isDark ? 'bg-slate-800/80 border-slate-700' : 'bg-slate-100 border-slate-200'}`}>
                                <td className="py-2 px-3">{overviewMode === 'week' ? 'WEEK TOTAL' : 'MONTH TOTAL'}</td>
                                <td className="py-2 px-2 text-center text-indigo-500">{overviewTotals.hc}</td>
                                <td className="py-2 px-2 text-center text-emerald-600 dark:text-emerald-300">{overviewTotals.maker}</td>
                                <td className="py-2 px-2 text-center text-amber-600 dark:text-amber-300">{overviewTotals.checker}</td>
                                <td className="py-2 px-2 text-center">{overviewTotals.wo}</td>
                                <td className="py-2 px-2 text-center text-red-600 dark:text-red-300">{overviewTotals.sl}</td>
                                <td className="py-2 px-2 text-center text-yellow-700 dark:text-yellow-300">{overviewTotals.pl}</td>
                                <td className="py-2 px-2 text-center">{overviewTotals.hd}</td>
                                <td className="py-2 px-2 text-center">{overviewTotals.mh}</td>
                                <td className="py-2 px-2 text-center">{overviewTotals.oh}</td>
                              </tr>
                            </tfoot>
                          </table>
                        </div>
                      </div>
                    </div>
                  </div>
                )}

                {/* -------------------- TAB 2: ROSTER -------------------- */}
                {activeTab === 'Roster' && (
                  <div className="space-y-4">
                    <WeekStripBar
                      weekStartIso={rosterWeekStartIso}
                      todayIso={istNow.iso}
                      onPrevWeek={() => setRosterWeekStartIso((d) => addDaysIso(d, -7))}
                      onThisWeek={() => setRosterWeekStartIso(getMondayIso(istNow.iso))}
                      onNextWeek={() => setRosterWeekStartIso((d) => addDaysIso(d, 7))}
                      dayCountsMap={rosterWeekCountsMap}
                    />

                    <div className={`rounded-2xl border px-4 py-3 flex flex-wrap items-center justify-between gap-2 text-xs ${cardCls}`}>
                      <div className="flex flex-wrap items-center gap-2">
                        <div className={`inline-flex p-0.5 rounded-xl border ${isDark ? 'bg-slate-950/60 border-slate-800' : 'bg-slate-100 border-slate-200'}`}>
                          <button type="button" onClick={() => setRosterViewMode('week')} className={`px-3 py-1 rounded-lg text-[11px] font-bold ${rosterViewMode === 'week' ? 'bg-indigo-600 text-white' : ''}`}>Single Week</button>
                          <button type="button" onClick={() => setRosterViewMode('month')} className={`px-3 py-1 rounded-lg text-[11px] font-bold ${rosterViewMode === 'month' ? 'bg-indigo-600 text-white' : ''}`}>All Month Weeks</button>
                        </div>
                        <button type="button" onClick={() => setActiveTab('Plan')} className="px-3 py-1.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-white text-[11px] font-extrabold">
                          ⚡ Auto-Plan 5W/2WO + M/C
                        </button>
                        <button
                          type="button"
                          onClick={() => handleAutoCaptureApplyNow(rosterWeekStartIso, addDaysIso(rosterWeekStartIso, 6))}
                          className="px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-[11px] font-extrabold"
                        >
                          Capture {wkndMinHc}–{Math.max(wkndMinHc, wkndMaxHc)} HC (1C)
                        </button>
                      </div>
                      <div className="flex flex-wrap items-center gap-2 text-[11px] font-bold">
                        {rosterWeekAutoCaptureIssues.length > 0 ? (
                          <span className="text-amber-600 dark:text-amber-300">
                            {rosterWeekAutoCaptureIssues.length} day(s) outside {wkndMinHc}–{wkndMaxHc} HC / 1C rule
                          </span>
                        ) : (
                          <span className="text-emerald-600 dark:text-emerald-300">
                            {wkndAutoCapture ? `Auto-Capture OK (${getAutoCaptureScopeLabel(autoCaptureScope)})` : 'Auto-Capture Off'}
                          </span>
                        )}
                      </div>
                    </div>

                    {rosterViewMode === 'week' ? (() => {
                      const wkIsos = Array.from({ length: 7 }, (_, i) => addDaysIso(rosterWeekStartIso, i));
                      return (
                        <PublishedRosterBoard
                          weekTitle={`Roster ${formatIsoToPortalDate(wkIsos[0])} to ${formatIsoToPortalDate(wkIsos[6])}`}
                          weekIsos={wkIsos}
                          publishedByLabel={publishedByLabel}
                          publishedAtStr={lastSyncStr}
                          rosterAgents={rosterAgents}
                          cells={cells}
                          currentViewerKey={loggedInAdmin && loggedInAdmin.inRoster !== false ? getAgentKey(loggedInAdmin) : ''}
                          isAdmin={true}
                          isDark={isDark}
                          minHc={planMinHc}
                          holidaysMap={holidaysMap}
                          onOpenHolidaySchedule={handleOpenHolidaySchedule}
                          onCellChange={handleCellChange}
                          onClickAgentName={(ag) => setActiveDateAgent(ag)}
                          onOpenFillWeek={() => handleQuickFillBlankWeek(rosterWeekStartIso)}
                          onRemoveWeek={() => handleClearWeek(wkIsos)}
                          onPublishNew={() => { setPublishError(''); setShowPublishModal(true); }}
                        />
                      );
                    })() : (
                      <div className="space-y-4">
                        <MonthlyPagesBar selectedMonthIso={selectedMonthIso} onChangeMonthIso={setSelectedMonthIso} isDark={isDark} />
                        {selectedMonthWeeks.map((wk) => (
                          <PublishedRosterBoard
                            key={wk.weekNum}
                            weekTitle={`${wk.label} · ${formatIsoToPortalDate(wk.startIso)} to ${formatIsoToPortalDate(wk.endIso)}`}
                            weekIsos={wk.dates}
                            publishedByLabel={publishedByLabel}
                            publishedAtStr={lastSyncStr}
                            rosterAgents={rosterAgents}
                            cells={cells}
                            currentViewerKey={loggedInAdmin && loggedInAdmin.inRoster !== false ? getAgentKey(loggedInAdmin) : ''}
                            isAdmin={true}
                            isDark={isDark}
                            minHc={planMinHc}
                            holidaysMap={holidaysMap}
                            onOpenHolidaySchedule={handleOpenHolidaySchedule}
                            onCellChange={handleCellChange}
                            onClickAgentName={(ag) => setActiveDateAgent(ag)}
                            onOpenFillWeek={() => handleQuickFillBlankWeek(getMondayIso(wk.startIso))}
                            onRemoveWeek={() => handleClearWeek(wk.dates)}
                          />
                        ))}
                      </div>
                    )}
                  </div>
                )}

                {/* -------------------- TAB 3: TEAM STATS -------------------- */}
                {activeTab === 'TeamStats' && (
                  <div className="space-y-4">
                    <MonthlyPagesBar selectedMonthIso={selectedMonthIso} onChangeMonthIso={setSelectedMonthIso} isDark={isDark} />
                    <div className="flex flex-wrap items-center justify-between gap-2">
                      <div className={`inline-flex p-1 rounded-xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-slate-100 border-slate-200'}`}>
                        <button type="button" onClick={() => setTeamStatsView('summary')} className={`px-3 py-1.5 rounded-lg text-xs font-extrabold ${teamStatsView === 'summary' ? 'bg-violet-600 text-white' : ''}`}>Monthly Totals</button>
                        <button type="button" onClick={() => setTeamStatsView('activity')} className={`px-3 py-1.5 rounded-lg text-xs font-extrabold ${teamStatsView === 'activity' ? 'bg-violet-600 text-white' : ''}`}>All Agents Activity &amp; Dates</button>
                      </div>
                      <div className="flex gap-1.5">
                        <button type="button" onClick={handleExportMonthCsv} className={`px-3 py-1.5 rounded-xl border text-xs font-bold ${btnSec}`}>Download CSV</button>
                        <button type="button" onClick={handleCopyMonthTemplate} className={`px-3 py-1.5 rounded-xl border text-xs font-bold ${btnSec}`}>Copy TSV</button>
                      </div>
                    </div>

                    {teamStatsView === 'summary' ? (
                      <div className={`rounded-3xl border overflow-hidden shadow-sm ${cardCls}`}>
                        <div className="px-5 py-4 border-b border-slate-200 dark:border-slate-800 flex flex-wrap items-center justify-between gap-2">
                          <div>
                            <h3 className="text-base sm:text-lg font-extrabold">{selectedMonthLabel} — Team Stats</h3>
                            <p className={`text-[11px] ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>Click any agent name to view their exact individual dates.</p>
                          </div>
                        </div>
                        <div className="overflow-x-auto nice-scroll">
                          <table className="w-full min-w-[780px] text-xs text-left">
                            <thead>
                              <tr className={`border-b text-[10px] font-extrabold uppercase ${isDark ? 'bg-slate-800/70 border-slate-700 text-slate-300' : 'bg-slate-50 border-slate-200 text-slate-500'}`}>
                                <th className="py-2.5 px-4">Agent</th>
                                <th className="py-2.5 px-2 text-center">HC</th>
                                <th className="py-2.5 px-2 text-center text-emerald-500">Maker</th>
                                <th className="py-2.5 px-2 text-center text-amber-500">Checker</th>
                                <th className="py-2.5 px-2 text-center text-indigo-500">M+C</th>
                                <th className="py-2.5 px-2 text-center">WO</th>
                                <th className="py-2.5 px-2 text-center text-purple-500">Sat/Sun WO</th>
                                <th className="py-2.5 px-2 text-center text-red-500">SL</th>
                                <th className="py-2.5 px-2 text-center text-yellow-600 dark:text-yellow-300">PL</th>
                                <th className="py-2.5 px-2 text-center">HD</th>
                                <th className="py-2.5 px-2 text-center">MH</th>
                                <th className="py-2.5 px-2 text-center">OH</th>
                                <th className="py-2.5 px-2 text-center">TR</th>
                              </tr>
                            </thead>
                            <tbody className="divide-y divide-slate-200/70 dark:divide-slate-800">
                              {rosterAgents.map((ag) => {
                                const k = getAgentKey(ag);
                                const st = calcAgentStatsForDates(cells, k, selectedMonthIsos);
                                return (
                                  <tr key={k} className={isDark ? 'hover:bg-slate-800/40' : 'hover:bg-slate-50'}>
                                    <td className="py-2.5 px-4">
                                      <button type="button" onClick={() => setActiveDateAgent(ag)} className="flex items-center gap-2 text-left hover:text-indigo-500 transition">
                                        <MemberAvatar name={ag.empName} seed={k} sizeCls="w-7 h-7 text-[10px]" />
                                        <div>
                                          <div className="font-extrabold">{ag.empName}</div>
                                          <div className="text-[10px] opacity-60">{ag.empId}</div>
                                        </div>
                                      </button>
                                    </td>
                                    <td className="py-2.5 px-2 text-center font-bold tabular-nums">{st.hc}</td>
                                    <td className="py-2.5 px-2 text-center font-bold text-emerald-600 dark:text-emerald-300 tabular-nums">{st.maker}</td>
                                    <td className="py-2.5 px-2 text-center font-bold text-amber-600 dark:text-amber-300 tabular-nums">{st.checker}</td>
                                    <td className="py-2.5 px-2 text-center font-extrabold text-indigo-600 dark:text-indigo-300 tabular-nums">{st.mcTotal}</td>
                                    <td className="py-2.5 px-2 text-center font-bold tabular-nums">{st.wo}</td>
                                    <td className="py-2.5 px-2 text-center font-bold text-purple-600 dark:text-purple-300 tabular-nums">{st.weekendWo} ({st.satWo}S/{st.sunWo}U)</td>
                                    <td className="py-2.5 px-2 text-center font-bold text-red-600 dark:text-red-300 tabular-nums">{st.sl}</td>
                                    <td className="py-2.5 px-2 text-center font-bold text-yellow-700 dark:text-yellow-300 tabular-nums">{st.pl}</td>
                                    <td className="py-2.5 px-2 text-center tabular-nums">{st.hd}</td>
                                    <td className="py-2.5 px-2 text-center tabular-nums">{st.mh}</td>
                                    <td className="py-2.5 px-2 text-center tabular-nums">{st.oh}</td>
                                    <td className="py-2.5 px-2 text-center tabular-nums">{st.tr}</td>
                                  </tr>
                                );
                              })}
                            </tbody>
                            <tfoot>
                              {(() => {
                                const tot = sumStatsList(rosterAgents.map((ag) => calcAgentStatsForDates(cells, getAgentKey(ag), selectedMonthIsos)));
                                return (
                                  <tr className={`border-t font-extrabold ${isDark ? 'bg-slate-800/80 border-slate-700' : 'bg-slate-100 border-slate-200'}`}>
                                    <td className="py-2.5 px-4">Team Total</td>
                                    <td className="py-2.5 px-2 text-center">{tot.hc}</td>
                                    <td className="py-2.5 px-2 text-center text-emerald-600 dark:text-emerald-300">{tot.maker}</td>
                                    <td className="py-2.5 px-2 text-center text-amber-600 dark:text-amber-300">{tot.checker}</td>
                                    <td className="py-2.5 px-2 text-center text-indigo-600 dark:text-indigo-300">{tot.mcTotal}</td>
                                    <td className="py-2.5 px-2 text-center">{tot.wo}</td>
                                    <td className="py-2.5 px-2 text-center text-purple-600 dark:text-purple-300">{tot.weekendWo} ({tot.satWo}S/{tot.sunWo}U)</td>
                                    <td className="py-2.5 px-2 text-center text-red-600 dark:text-red-300">{tot.sl}</td>
                                    <td className="py-2.5 px-2 text-center text-yellow-700 dark:text-yellow-300">{tot.pl}</td>
                                    <td className="py-2.5 px-2 text-center">{tot.hd}</td>
                                    <td className="py-2.5 px-2 text-center">{tot.mh}</td>
                                    <td className="py-2.5 px-2 text-center">{tot.oh}</td>
                                    <td className="py-2.5 px-2 text-center">{tot.tr}</td>
                                  </tr>
                                );
                              })()}
                            </tfoot>
                          </table>
                        </div>
                      </div>
                    ) : (
                      <div className={`rounded-3xl border p-5 shadow-sm ${cardCls}`}>
                        <AllAgentsActivityPanel
                          rosterAgents={rosterAgents}
                          cells={cells}
                          monthLabel={selectedMonthLabel}
                          monthIsos={selectedMonthIsos}
                          yearIsos={selectedYearAllIsos}
                          year={selectedYear}
                          isDark={isDark}
                          onClickAgentName={(ag) => setActiveDateAgent(ag)}
                        />
                      </div>
                    )}
                  </div>
                )}

                {/* -------------------- TAB 4: DAILY COUNTS -------------------- */}
                {activeTab === 'Daily' && (
                  <div className="space-y-4">
                    <MonthlyPagesBar selectedMonthIso={selectedMonthIso} onChangeMonthIso={setSelectedMonthIso} isDark={isDark} />
                    <div className={`inline-flex p-1 rounded-xl border ${isDark ? 'bg-slate-900 border-slate-800' : 'bg-slate-100 border-slate-200'}`}>
                      <button type="button" onClick={() => setDailyView('table')} className={`px-3 py-1.5 rounded-lg text-xs font-extrabold ${dailyView === 'table' ? 'bg-sky-600 text-white' : ''}`}>Daily HC Table</button>
                      <button type="button" onClick={() => setDailyView('activity')} className={`px-3 py-1.5 rounded-lg text-xs font-extrabold ${dailyView === 'activity' ? 'bg-sky-600 text-white' : ''}`}>All Agents Activity</button>
                    </div>

                    {dailyView === 'table' ? (
                      <div className={`rounded-3xl border overflow-hidden shadow-sm ${cardCls}`}>
                        <div className="px-5 py-4 border-b border-slate-200 dark:border-slate-800">
                          <h3 className="text-base sm:text-lg font-extrabold">{selectedMonthLabel} — Daily Headcount &amp; Shift Breakdown</h3>
                        </div>
                        <div className="overflow-x-auto nice-scroll">
                          <table className="w-full min-w-[700px] text-xs text-left">
                            <thead>
                              <tr className={`border-b text-[10px] font-extrabold uppercase ${isDark ? 'bg-slate-800/70 border-slate-700 text-slate-300' : 'bg-slate-50 border-slate-200 text-slate-500'}`}>
                                <th className="py-2.5 px-4">Date</th>
                                <th className="py-2.5 px-2 text-center">HC</th>
                                <th className="py-2.5 px-2 text-center text-emerald-500">Maker</th>
                                <th className="py-2.5 px-2 text-center text-amber-500">Checker</th>
                                <th className="py-2.5 px-2 text-center">WO</th>
                                <th className="py-2.5 px-2 text-center text-red-500">SL</th>
                                <th className="py-2.5 px-2 text-center text-yellow-600 dark:text-yellow-300">PL</th>
                                <th className="py-2.5 px-2 text-center">HD</th>
                                <th className="py-2.5 px-2 text-center">MH</th>
                                <th className="py-2.5 px-2 text-center">OH</th>
                                <th className="py-2.5 px-3">Holiday / Action</th>
                              </tr>
                            </thead>
                            <tbody className="divide-y divide-slate-200/70 dark:divide-slate-800">
                              {selectedMonthIsos.map((iso) => {
                                const dt = parseIsoUtc(iso);
                                const st = calcDayStats(cells, rosterAgents, iso);
                                const hol = holidaysMap[iso];
                                const isWknd = dt.getUTCDay() === 0 || dt.getUTCDay() === 6;
                                const isToday = iso === istNow.iso;
                                const lowHc = st.hc > 0 && st.hc < planMinHc;
                                return (
                                  <tr key={iso} className={isToday ? (isDark ? 'bg-indigo-500/15' : 'bg-indigo-50') : (isDark ? 'hover:bg-slate-800/40' : 'hover:bg-slate-50')}>
                                    <td className="py-2 px-4 font-bold whitespace-nowrap tabular-nums">
                                      <span className={isWknd ? 'text-rose-500' : ''}>{DAY_SHORT[dt.getUTCDay()]}, {formatIsoToDmy(iso)}</span>
                                      {isToday && <span className="ml-1.5 px-1.5 py-0.5 rounded bg-indigo-600 text-white text-[8px] font-extrabold">TODAY</span>}
                                    </td>
                                    <td className={`py-2 px-2 text-center font-extrabold tabular-nums ${lowHc ? 'text-red-500' : 'text-indigo-500'}`}>{st.hc}</td>
                                    <td className="py-2 px-2 text-center font-bold text-emerald-600 dark:text-emerald-300 tabular-nums">{st.maker}</td>
                                    <td className="py-2 px-2 text-center font-bold text-amber-600 dark:text-amber-300 tabular-nums">{st.checker}</td>
                                    <td className="py-2 px-2 text-center font-bold tabular-nums">{st.wo}</td>
                                    <td className="py-2 px-2 text-center font-bold text-red-600 dark:text-red-300 tabular-nums">{st.sl}</td>
                                    <td className="py-2 px-2 text-center font-bold text-yellow-700 dark:text-yellow-300 tabular-nums">{st.pl}</td>
                                    <td className="py-2 px-2 text-center tabular-nums">{st.hd}</td>
                                    <td className="py-2 px-2 text-center tabular-nums">{st.mh}</td>
                                    <td className="py-2 px-2 text-center tabular-nums">{st.oh}</td>
                                    <td className="py-2 px-3">
                                      {hol ? (
                                        <button type="button" onClick={() => handleOpenHolidaySchedule(hol)} className={`px-2 py-0.5 rounded-full border text-[10px] font-extrabold ${hol.type === 'OH' ? 'bg-fuchsia-500/15 text-fuchsia-600 dark:text-fuchsia-300 border-fuchsia-400/40' : 'bg-purple-500/15 text-purple-600 dark:text-purple-300 border-purple-400/40'}`}>
                                          {hol.type}: {hol.name}
                                        </button>
                                      ) : <span className="opacity-35">—</span>}
                                    </td>
                                  </tr>
                                );
                              })}
                            </tbody>
                          </table>
                        </div>
                      </div>
                    ) : (
                      <div className={`rounded-3xl border p-5 shadow-sm ${cardCls}`}>
                        <AllAgentsActivityPanel
                          rosterAgents={rosterAgents}
                          cells={cells}
                          monthLabel={selectedMonthLabel}
                          monthIsos={selectedMonthIsos}
                          yearIsos={selectedYearAllIsos}
                          year={selectedYear}
                          isDark={isDark}
                          onClickAgentName={(ag) => setActiveDateAgent(ag)}
                        />
                      </div>
                    )}
                  </div>
                )}

                {/* -------------------- TAB 5: AUTO-PLAN -------------------- */}
                {activeTab === 'Plan' && (
                  <div className="space-y-4">
                    <div className={`rounded-3xl border p-5 space-y-5 shadow-sm ${cardCls}`}>
                      <div>
                        <h2 className="text-lg sm:text-xl font-extrabold">Auto-Plan Roster (5 Days Working / 2 Week Offs)</h2>
                        <p className={`text-xs mt-0.5 ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>
                          Generate balanced Maker &amp; Checker rosters across 1–4 weeks or a whole month, compare 4 drafts, and apply with 1 click.
                        </p>
                      </div>

                      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-3 text-xs">
                        <div className="space-y-1">
                          <label className="font-extrabold">Planning Scope</label>
                          <select value={planScope} onChange={(e) => setPlanScope(e.target.value)} className={`w-full px-3 py-2 rounded-xl border font-bold ${inputCls}`}>
                            {DRAFT_SCOPE_OPTIONS.map((o) => <option key={o.id} value={o.id}>{o.label}</option>)}
                          </select>
                        </div>

                        {planScope === 'MONTH' ? (
                          <div className="space-y-1">
                            <label className="font-extrabold">Target Month</label>
                            <input type="month" value={planMonthIso} onChange={(e) => setPlanMonthIso(e.target.value)} className={`w-full px-3 py-2 rounded-xl border font-bold ${inputCls}`} />
                          </div>
                        ) : (
                          <div className="space-y-1">
                            <label className="font-extrabold">Start Week (Monday)</label>
                            <input type="date" value={planStartIso} onChange={(e) => setPlanStartIso(e.target.value)} className={`w-full px-3 py-2 rounded-xl border font-bold ${inputCls}`} />
                          </div>
                        )}

                        <div className="space-y-1">
                          <label className="font-extrabold">Week Off Pattern</label>
                          <select value={planWoPattern} onChange={(e) => setPlanWoPattern(e.target.value)} className={`w-full px-3 py-2 rounded-xl border font-bold ${inputCls}`}>
                            <option value="CONSECUTIVE">2 Consecutive WOs</option>
                            <option value="BALANCED">Any Balanced 2 WOs</option>
                          </select>
                        </div>

                        <div className="space-y-1">
                          <label className="font-extrabold">Standard Daily Min HC</label>
                          <select value={planMinHc} onChange={(e) => setPlanMinHc(Number(e.target.value))} className={`w-full px-3 py-2 rounded-xl border font-bold ${inputCls}`}>
                            <option value={3}>Min 3 HC / day</option>
                            <option value={4}>Min 4 HC / day</option>
                            <option value={5}>Min 5 HC / day</option>
                            <option value={6}>Min 6 HC / day</option>
                          </select>
                        </div>
                      </div>

                      {maxAgentsNote && (
                        <div className={`rounded-2xl border px-3.5 py-2.5 text-[11px] font-semibold ${isDark ? 'bg-amber-500/10 border-amber-500/30 text-amber-200' : 'bg-amber-50 border-amber-200 text-amber-900'}`}>
                          {maxAgentsNote}
                        </div>
                      )}

                      {/* Maker / Checker Split Rules */}
                      <div className={`rounded-2xl border p-4 space-y-3 ${isDark ? 'bg-slate-950/50 border-slate-800' : 'bg-slate-50/80 border-slate-200'}`}>
                        <div className="flex flex-wrap items-center justify-between gap-2">
                          <div>
                            <div className="text-xs font-extrabold">Maker / Checker HC Split Rules</div>
                            <div className="text-[11px] opacity-75">{formatHcSplitSummary(planSplitMode, planHcSplitRules, planMinCheckers)}</div>
                          </div>
                          <div className="flex flex-wrap items-center gap-2 text-xs">
                            <select value={planSplitMode} onChange={(e) => setPlanSplitMode(e.target.value)} className={`px-2.5 py-1.5 rounded-xl border font-bold ${inputCls}`}>
                              <option value="HC_RULE">Use HC Split Rules</option>
                              <option value="FIXED">Fixed Checkers / day</option>
                            </select>
                            {planSplitMode === 'FIXED' ? (
                              <input type="number" min={0} max={rosterAgents.length || 6} value={planMinCheckers} onChange={(e) => setPlanMinCheckers(Math.max(0, Number(e.target.value) || 0))} className={`w-16 px-2.5 py-1.5 rounded-xl border font-bold ${inputCls}`} />
                            ) : (
                              <button type="button" onClick={() => setShowHcRulesDrawer((v) => !v)} className={`px-3 py-1.5 rounded-xl border font-bold ${btnSec}`}>
                                {showHcRulesDrawer ? 'Hide Rules' : 'Customize Rules'}
                              </button>
                            )}
                          </div>
                        </div>

                        {showHcRulesDrawer && planSplitMode === 'HC_RULE' && (
                          <div className="space-y-2 pt-2 border-t border-slate-200 dark:border-slate-800">
                            <div className="grid grid-cols-2 sm:grid-cols-4 gap-2 text-xs">
                              {[1, 2, 3, 4, 5, 6, 7, 8].map((hc) => {
                                const rule = planHcSplitRules[hc] || DEFAULT_HC_SPLIT_RULES[hc];
                                return (
                                  <div key={hc} className={`rounded-xl border p-2 flex items-center justify-between gap-2 ${isDark ? 'bg-slate-900 border-slate-700' : 'bg-white border-slate-200'}`}>
                                    <span className="font-extrabold">HC {hc}</span>
                                    <label className="inline-flex items-center gap-1 text-[10px] font-bold">
                                      <span>C:</span>
                                      <input
                                        type="number"
                                        min={0}
                                        max={hc}
                                        value={rule.checkers}
                                        onChange={(e) => {
                                          const c = Math.max(0, Math.min(hc, Number(e.target.value) || 0));
                                          setPlanHcSplitRules((prev) => ({ ...prev, [hc]: { hc, makers: hc - c, checkers: c } }));
                                        }}
                                        className={`w-12 px-1.5 py-0.5 rounded border text-center font-extrabold ${inputCls}`}
                                      />
                                    </label>
                                    <span className="text-[10px] font-bold text-emerald-600 dark:text-emerald-300">{rule.makers}M</span>
                                  </div>
                                );
                              })}
                            </div>
                            <button type="button" onClick={() => setPlanHcSplitRules(sanitizeHcSplitRules(DEFAULT_HC_SPLIT_RULES, 8))} className="text-[11px] font-extrabold text-indigo-600 dark:text-indigo-400 hover:underline">
                              Reset Default Split Rules
                            </button>
                          </div>
                        )}
                      </div>

                      {/* Auto-Capture 4-3 HC (3-2 Maker + 1 Checker) & Holiday Handling */}
                      <div className="grid grid-cols-1 lg:grid-cols-2 gap-3">
                        <div className={`rounded-2xl border p-4 space-y-3 text-xs ${isDark ? 'bg-emerald-500/10 border-emerald-500/30' : 'bg-emerald-50/70 border-emerald-200'}`}>
                          <div className="flex items-center justify-between gap-2">
                            <div>
                              <div className="font-extrabold text-emerald-800 dark:text-emerald-300">Auto-Capture 4–3 HC (3–2M + 1C)</div>
                              <div className="text-[11px] opacity-80">Forces 4 HC → 3M/1C and 3 HC → 2M/1C on target days.</div>
                            </div>
                            <label className="inline-flex items-center gap-1.5 font-extrabold cursor-pointer">
                              <input type="checkbox" checked={wkndAutoCapture} onChange={(e) => setWkndAutoCapture(e.target.checked)} />
                              <span>{wkndAutoCapture ? 'ON' : 'OFF'}</span>
                            </label>
                          </div>
                          <div className="grid grid-cols-3 gap-2">
                            <select value={autoCaptureScope} onChange={(e) => setAutoCaptureScope(e.target.value)} className={`px-2 py-1.5 rounded-xl border font-bold ${inputCls}`}>
                              <option value="WEEKEND">Sat &amp; Sun</option>
                              <option value="WEEKDAY">Mon–Fri Only</option>
                              <option value="ALL">All Days</option>
                            </select>
                            <select value={wkndMinHc} onChange={(e) => setWkndMinHc(Number(e.target.value))} className={`px-2 py-1.5 rounded-xl border font-bold ${inputCls}`}>
                              <option value={2}>Min 2 HC</option>
                              <option value={3}>Min 3 HC</option>
                              <option value={4}>Min 4 HC</option>
                            </select>
                            <select value={wkndMaxHc} onChange={(e) => setWkndMaxHc(Number(e.target.value))} className={`px-2 py-1.5 rounded-xl border font-bold ${inputCls}`}>
                              <option value={3}>Max 3 HC</option>
                              <option value={4}>Max 4 HC</option>
                              <option value={5}>Max 5 HC</option>
                            </select>
                          </div>
                          <button type="button" onClick={() => handleAutoCaptureApplyNow()} className="px-3.5 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold">
                            Capture &amp; Fix Range Now
                          </button>
                        </div>

                        <div className={`rounded-2xl border p-4 space-y-3 text-xs ${isDark ? 'bg-purple-500/10 border-purple-500/30' : 'bg-purple-50/70 border-purple-200'}`}>
                          <div>
                            <div className="font-extrabold text-purple-800 dark:text-purple-300">Holiday Handling (MH / OH)</div>
                            <div className="text-[11px] opacity-80">Controls how Mandatory &amp; Optional holidays are scheduled during Auto-Plan.</div>
                          </div>
                          <div className="grid grid-cols-1 sm:grid-cols-2 gap-2">
                            <select value={holidayMode} onChange={(e) => setHolidayMode(e.target.value)} className={`px-2.5 py-1.5 rounded-xl border font-bold ${inputCls}`}>
                              <option value="STAFF_MIN">Staff Min HC + MH/OH Rest</option>
                              <option value="ALL_HOLIDAY">Stamp MH / OH for All</option>
                              <option value="IGNORE">Ignore Holidays</option>
                            </select>
                            <select value={holidayMinHc} onChange={(e) => setHolidayMinHc(Number(e.target.value))} className={`px-2.5 py-1.5 rounded-xl border font-bold ${inputCls}`}>
                              {[1, 2, 3, 4, 5, 6].map((n) => <option key={n} value={n}>Staff {n} HC on Holiday</option>)}
                            </select>
                          </div>
                          <button type="button" onClick={() => setActiveTab('Holidays')} className={`px-3.5 py-1.5 rounded-xl border font-bold ${btnSec}`}>
                            Manage Holiday Calendar →
                          </button>
                        </div>
                      </div>

                      {/* Primary Action Buttons */}
                      <div className="flex flex-wrap gap-2 pt-1">
                        <button type="button" onClick={handleQuickAutoGenerate} className="px-4 py-2.5 rounded-xl bg-gradient-to-r from-indigo-600 to-emerald-600 hover:brightness-110 text-white text-xs font-extrabold shadow-md">
                          ⚡ Auto-Generate &amp; Apply (5W / 2WO + M/C)
                        </button>
                        <button type="button" onClick={() => handleGenerateFourDrafts()} className="px-4 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-white text-xs font-extrabold">
                          Generate 4 Drafts (Compare First)
                        </button>
                        <button type="button" onClick={handleRebalanceMcOnly} className={`px-4 py-2.5 rounded-xl border text-xs font-extrabold ${btnSec}`}>
                          Rebalance M/C Only (Keep WOs)
                        </button>
                      </div>
                    </div>

                    {/* Draft 1-4 Comparison */}
                    {savedDrafts.length > 0 && (
                      <div className="space-y-4">
                        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
                          {savedDrafts.map((d) => {
                            const analytics = computeDraftAnalytics(d, rosterAgents, planMinHc);
                            const isSel = selectedDraft && d.id === selectedDraft.id;
                            const isApplied = appliedDraftId === d.id;
                            return (
                              <div
                                key={d.id}
                                onClick={() => setSelectedDraftId(d.id)}
                                className={`cursor-pointer rounded-2xl border p-4 space-y-2.5 transition ${
                                  isSel
                                    ? 'border-indigo-500 ring-2 ring-indigo-500/30 ' + cardCls
                                    : cardCls
                                }`}
                              >
                                <div className="flex items-start justify-between gap-2">
                                  <div>
                                    <div className="text-[10px] font-extrabold uppercase tracking-wider text-indigo-500">{d.label}</div>
                                    <div className="text-sm font-extrabold">{d.strategyName}</div>
                                  </div>
                                  {isApplied && <span className="px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-600 dark:text-emerald-300 text-[9px] font-extrabold">APPLIED</span>}
                                </div>
                                <p className="text-[11px] opacity-75 leading-snug">{d.description}</p>
                                <div className="flex flex-wrap gap-2 text-[10px] font-extrabold">
                                  <span className="text-indigo-500">Min {analytics.minDayHc} HC</span>
                                  <span className="text-emerald-500">Avg {analytics.avgDayHc}</span>
                                  {analytics.lowHcDays > 0 && <span className="text-red-500">{analytics.lowHcDays} low</span>}
                                </div>
                                <div className="flex gap-1.5 pt-1">
                                  <button type="button" onClick={(e) => { e.stopPropagation(); handleApplyDraft(d); }} className="flex-1 py-1.5 rounded-lg bg-indigo-600 hover:bg-indigo-500 text-white text-[11px] font-extrabold">Apply</button>
                                  <button type="button" onClick={(e) => { e.stopPropagation(); handleShuffleOneDraft(d.variantIdx); }} className={`px-2.5 py-1.5 rounded-lg border text-[11px] font-bold ${btnSec}`}>Shuffle</button>
                                </div>
                              </div>
                            );
                          })}
                        </div>

                        {selectedDraft && selectedDraftAnalytics && (
                          <div className={`rounded-3xl border overflow-hidden shadow-sm ${cardCls}`}>
                            <div className="px-5 py-3.5 border-b border-slate-200 dark:border-slate-800 flex flex-wrap items-center justify-between gap-2">
                              <div>
                                <h3 className="text-sm sm:text-base font-extrabold">{selectedDraft.label} Preview — {selectedDraft.strategyName}</h3>
                                <p className="text-[11px] opacity-70">{selectedDraft.scopeLabel}</p>
                              </div>
                              <button type="button" onClick={() => handleApplyDraft(selectedDraft)} className="px-3.5 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-extrabold">
                                Apply {selectedDraft.label} to Active Roster
                              </button>
                            </div>
                            <div className="overflow-x-auto nice-scroll">
                              <table className="w-full min-w-[760px] text-[11px] text-left">
                                <thead>
                                  <tr className={`border-b text-[9px] font-extrabold uppercase ${isDark ? 'bg-slate-800/70 border-slate-700 text-slate-300' : 'bg-slate-50 border-slate-200 text-slate-500'}`}>
                                    <th className={`py-2 px-3 sticky left-0 z-10 min-w-[160px] ${isDark ? 'bg-slate-800' : 'bg-slate-50'}`}>Agent</th>
                                    {selectedDraftAnalytics.dayRows.map((d) => (
                                      <th key={d.iso} className="py-2 px-1 text-center">
                                        <div>{DAY_SHORT[d.dt.getUTCDay()]}</div>
                                        <div className="opacity-70">{formatIsoToShortDmy(d.iso)}</div>
                                      </th>
                                    ))}
                                    <th className="py-2 px-2 text-center">Work / WO</th>
                                  </tr>
                                </thead>
                                <tbody className="divide-y divide-slate-200/70 dark:divide-slate-800">
                                  {selectedDraftAnalytics.agentRows.map((ar) => (
                                    <tr key={ar.key}>
                                      <td className={`py-1.5 px-3 font-extrabold sticky left-0 z-10 ${isDark ? 'bg-slate-900' : 'bg-white'}`}>{ar.agent.empName}</td>
                                      {selectedDraftAnalytics.dayRows.map((d) => {
                                        const c = String((selectedDraft.cells[ar.key] && selectedDraft.cells[ar.key][d.iso]) || '');
                                        const m = getShiftMeta(c);
                                        return (
                                          <td key={d.iso} className="py-1.5 px-1 text-center">
                                            {m ? (
                                              <span className={`inline-block w-8 py-0.5 rounded border text-[9px] font-extrabold ${isDark ? m.badgeDark : m.badgeLight}`}>{m.code}</span>
                                            ) : '—'}
                                          </td>
                                        );
                                      })}
                                      <td className="py-1.5 px-2 text-center font-extrabold whitespace-nowrap tabular-nums">
                                        {ar.stats.hc}W / {ar.stats.wo}WO
                                      </td>
                                    </tr>
                                  ))}
                                </tbody>
                                <tfoot>
                                  <tr className={`border-t text-[9px] font-extrabold ${isDark ? 'bg-slate-800/70 border-slate-700' : 'bg-slate-50 border-slate-200'}`}>
                                    <td className={`py-2 px-3 sticky left-0 z-10 ${isDark ? 'bg-slate-800' : 'bg-slate-50'}`}>HC (M/C)</td>
                                    {selectedDraftAnalytics.dayRows.map((d) => (
                                      <td key={d.iso} className="py-2 px-1 text-center tabular-nums">
                                        <div>{d.stats.hc}</div>
                                        <div className="opacity-70">{d.stats.maker}/{d.stats.checker}</div>
                                      </td>
                                    ))}
                                    <td />
                                  </tr>
                                </tfoot>
                              </table>
                            </div>
                          </div>
                        )}
                      </div>
                    )}
                  </div>
                )}

                {/* -------------------- TAB 6: HOLIDAYS (MH / OH) -------------------- */}
                {activeTab === 'Holidays' && (
                  <div className="space-y-4">
                    <div className={`rounded-3xl border p-5 space-y-4 shadow-sm ${cardCls}`}>
                      <div className="flex flex-wrap items-start justify-between gap-3">
                        <div>
                          <h2 className="text-lg sm:text-xl font-extrabold">Holiday Calendar — Mandatory (MH) &amp; Optional (OH)</h2>
                          <p className={`text-xs mt-0.5 ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>
                            Auto-fetch Karnataka/India holidays, import Google Calendar .ics files, and schedule working agents on any holiday.
                          </p>
                        </div>
                        <div className="flex flex-wrap items-center gap-2">
                          <select value={holidayYear} onChange={(e) => setHolidayYear(Number(e.target.value))} className={`px-2.5 py-1.5 rounded-xl border text-xs font-extrabold ${inputCls}`}>
                            {AVAILABLE_YEARS.map((y) => <option key={y} value={y}>{y}</option>)}
                          </select>
                          <button type="button" disabled={isFetchingHolidays} onClick={() => handleAutoFetchHolidays(holidayYear)} className="px-3.5 py-1.5 rounded-xl bg-purple-600 hover:bg-purple-500 text-white text-xs font-extrabold">
                            {isFetchingHolidays ? 'Fetching…' : `↻ Auto-Fetch ${holidayYear} Holidays`}
                          </button>
                          <button type="button" onClick={() => setShowIcsImport((v) => !v)} className={`px-3 py-1.5 rounded-xl border text-xs font-bold ${btnSec}`}>
                            {showIcsImport ? 'Hide .ics Import' : 'Import .ics Calendar'}
                          </button>
                        </div>
                      </div>

                      {showIcsImport && (
                        <div className={`rounded-2xl border p-3.5 space-y-2.5 text-xs ${isDark ? 'bg-slate-950/50 border-slate-800' : 'bg-slate-50 border-slate-200'}`}>
                          <div className="font-extrabold">Import Google Calendar / Outlook (.ics)</div>
                          <div className="flex flex-wrap gap-2">
                            <input type="url" value={icsUrlInput} onChange={(e) => setIcsUrlInput(e.target.value)} placeholder="https://calendar.google.com/calendar/ical/.../basic.ics" className={`flex-1 min-w-[220px] px-3 py-2 rounded-xl border ${inputCls}`} />
                            <button type="button" disabled={isFetchingHolidays} onClick={handleFetchIcsUrl} className="px-3.5 py-2 rounded-xl bg-indigo-600 text-white font-extrabold">Fetch URL</button>
                            <button type="button" onClick={() => icsInputRef.current && icsInputRef.current.click()} className={`px-3.5 py-2 rounded-xl border font-bold ${btnSec}`}>Upload .ics File</button>
                          </div>
                        </div>
                      )}

                      <form onSubmit={handleAddCustomHoliday} className={`rounded-2xl border p-3.5 flex flex-wrap items-end gap-2 text-xs ${isDark ? 'bg-slate-950/40 border-slate-800' : 'bg-slate-50/70 border-slate-200'}`}>
                        <div className="space-y-1">
                          <label className="font-bold">Date</label>
                          <input type="date" value={customHolDate} onChange={(e) => setCustomHolDate(e.target.value)} className={`px-2.5 py-1.5 rounded-xl border font-semibold ${inputCls}`} />
                        </div>
                        <div className="space-y-1 flex-1 min-w-[180px]">
                          <label className="font-bold">Holiday Name</label>
                          <input type="text" value={customHolName} onChange={(e) => setCustomHolName(e.target.value)} placeholder="e.g., Team Foundation Day" className={`w-full px-3 py-1.5 rounded-xl border ${inputCls}`} />
                        </div>
                        <div className="space-y-1">
                          <label className="font-bold">Type</label>
                          <select value={customHolType} onChange={(e) => setCustomHolType(e.target.value)} className={`px-2.5 py-1.5 rounded-xl border font-bold ${inputCls}`}>
                            <option value="MH">Mandatory (MH)</option>
                            <option value="OH">Optional (OH)</option>
                          </select>
                        </div>
                        <button type="submit" className="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold">+ Add Holiday</button>
                      </form>

                      <div className="flex flex-wrap gap-1.5">
                        {[
                          { id: 'ALL', label: `All ${holidayYear}` },
                          { id: 'UPCOMING', label: 'Upcoming' },
                          { id: 'MH', label: 'Mandatory (MH)' },
                          { id: 'OH', label: 'Optional (OH)' }
                        ].map((f) => (
                          <button key={f.id} type="button" onClick={() => setHolidayFilter(f.id)} className={`px-3 py-1.5 rounded-full border text-[11px] font-bold ${holidayFilter === f.id ? 'bg-purple-600 text-white border-purple-600' : btnSec}`}>
                            {f.label}
                          </button>
                        ))}
                      </div>

                      {filteredHolidays.length === 0 ? (
                        <div className="py-8 text-center text-xs opacity-60">No holidays found for this filter. Click Auto-Fetch Holidays above.</div>
                      ) : (
                        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3">
                          {filteredHolidays.map((h) => {
                            const st = calcDayStats(cells, rosterAgents, h.iso);
                            const dt = parseIsoUtc(h.iso);
                            return (
                              <div key={h.iso} className={`rounded-2xl border p-4 space-y-3 ${isDark ? 'bg-slate-950/50 border-slate-800' : 'bg-white border-slate-200'}`}>
                                <div className="flex items-start justify-between gap-2">
                                  <div>
                                    <div className="flex items-center gap-1.5">
                                      <button
                                        type="button"
                                        title="Click to switch MH / OH"
                                        onClick={() => handleToggleHolidayType(h.iso)}
                                        className={`px-2 py-0.5 rounded-full border text-[10px] font-extrabold ${
                                          h.type === 'OH' ? 'bg-fuchsia-500/20 text-fuchsia-700 dark:text-fuchsia-300 border-fuchsia-400/50' : 'bg-purple-500/20 text-purple-700 dark:text-purple-300 border-purple-400/50'
                                        }`}
                                      >
                                        {h.type === 'OH' ? 'Optional (OH)' : 'Mandatory (MH)'}
                                      </button>
                                      <span className="text-[10px] opacity-60">{h.source}</span>
                                    </div>
                                    <div className="text-sm font-extrabold mt-1.5">{h.name}</div>
                                    <div className="text-[11px] opacity-70 tabular-nums">{DAY_SHORT[dt.getUTCDay()]}, {formatIsoToDmy(h.iso)}</div>
                                  </div>
                                  <button type="button" onClick={() => handleDeleteHoliday(h.iso)} title="Remove holiday" className="text-xs opacity-50 hover:opacity-100 hover:text-red-500 px-1.5">×</button>
                                </div>
                                <div className="text-[10px] font-bold flex flex-wrap gap-2 opacity-85">
                                  <span className="text-emerald-600 dark:text-emerald-300">M:{st.maker}</span>
                                  <span className="text-amber-600 dark:text-amber-300">C:{st.checker}</span>
                                  <span className="text-purple-600 dark:text-purple-300">MH:{st.mh}</span>
                                  <span className="text-fuchsia-600 dark:text-fuchsia-300">OH:{st.oh}</span>
                                  <span>WO:{st.wo}</span>
                                </div>
                                <div className="flex flex-wrap gap-1.5">
                                  <button type="button" onClick={() => handleOpenHolidaySchedule(h)} className="flex-1 py-1.5 px-2.5 rounded-xl bg-purple-600 hover:bg-purple-500 text-white text-[11px] font-extrabold">
                                    Schedule Agents
                                  </button>
                                  <button type="button" onClick={() => handleQuickStaffHoliday(h, 'STAFF')} className={`py-1.5 px-2.5 rounded-xl border text-[10px] font-bold ${btnSec}`}>
                                    Auto-Staff {holidayMinHc}
                                  </button>
                                  <button type="button" onClick={() => handleQuickStaffHoliday(h, 'ALL')} className={`py-1.5 px-2.5 rounded-xl border text-[10px] font-bold ${btnSec}`}>
                                    All {h.type}
                                  </button>
                                </div>
                              </div>
                            );
                          })}
                        </div>
                      )}
                    </div>
                  </div>
                )}

                {/* -------------------- TAB 7: REQUESTS -------------------- */}
                {activeTab === 'Requests' && (
                  <div className={`rounded-3xl border p-5 space-y-4 shadow-sm ${cardCls}`}>
                    <div className="flex flex-wrap items-center justify-between gap-2">
                      <div>
                        <h2 className="text-lg sm:text-xl font-extrabold">Leave &amp; Shift Swap Requests</h2>
                        <p className={`text-xs ${isDark ? 'text-slate-400' : 'text-slate-500'}`}>Approving updates the roster automatically (with Undo support).</p>
                      </div>
                      <div className="flex flex-wrap gap-1.5">
                        <button type="button" onClick={() => openRequestModal('SL')} className="px-3 py-1.5 rounded-xl bg-red-600 text-white text-xs font-extrabold">+ SL Request</button>
                        <button type="button" onClick={() => openRequestModal('PL')} className="px-3 py-1.5 rounded-xl bg-yellow-400 text-yellow-950 text-xs font-extrabold">+ PL Request</button>
                        <button type="button" onClick={() => openRequestModal('Swap')} className="px-3 py-1.5 rounded-xl bg-indigo-600 text-white text-xs font-extrabold">+ Swap</button>
                      </div>
                    </div>

                    <div className="flex flex-wrap gap-1.5">
                      {['ALL', 'Pending', 'Approved', 'Rejected'].map((st) => (
                        <button key={st} type="button" onClick={() => setReqFilter(st)} className={`px-3 py-1 rounded-full border text-[11px] font-bold ${reqFilter === st ? 'bg-rose-600 text-white border-rose-600' : btnSec}`}>
                          {st} ({st === 'ALL' ? requests.length : requests.filter((r) => r.status === st).length})
                        </button>
                      ))}
                    </div>

                    <div className="space-y-2.5">
                      {requests.filter((r) => reqFilter === 'ALL' || r.status === reqFilter).length === 0 ? (
                        <div className="py-8 text-center text-xs opacity-60">No requests in this view.</div>
                      ) : (
                        requests
                          .filter((r) => reqFilter === 'ALL' || r.status === reqFilter)
                          .map((r) => (
                            <div key={r.id} className={`rounded-2xl border p-4 flex flex-wrap items-center justify-between gap-3 text-xs ${isDark ? 'bg-slate-950/50 border-slate-800' : 'bg-slate-50 border-slate-200'}`}>
                              <div className="space-y-1">
                                <div className="flex flex-wrap items-center gap-2 font-extrabold">
                                  <span className={`px-2 py-0.5 rounded-full border text-[10px] ${
                                    r.type === 'SL' ? 'bg-red-100 text-red-800 border-red-300' : r.type === 'PL' ? 'bg-yellow-200 text-yellow-950 border-yellow-400' : 'bg-indigo-100 text-indigo-800 border-indigo-300'
                                  }`}>{r.type}</span>
                                  <span>{r.agentName}</span>
                                  {r.swapWithName && <span className="opacity-70">↔ {r.swapWithName}</span>}
                                  <span className="tabular-nums opacity-75">· {formatIsoToDmy(r.fromIso)} – {formatIsoToDmy(r.toIso)}</span>
                                </div>
                                <div className="opacity-80">{r.reason}</div>
                                <div className="text-[10px] opacity-55">Submitted {r.createdAt}</div>
                              </div>
                              <div className="flex items-center gap-2">
                                {r.status === 'Pending' ? (
                                  <>
                                    <button type="button" onClick={() => handleApproveRequest(r)} className="px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold">Approve</button>
                                    <button type="button" onClick={() => handleRejectRequest(r)} className="px-3 py-1.5 rounded-xl border border-red-500/40 text-red-600 dark:text-red-300 font-extrabold">Reject</button>
                                  </>
                                ) : (
                                  <span className={`px-2.5 py-1 rounded-full text-[10px] font-extrabold ${
                                    r.status === 'Approved' ? 'bg-emerald-500/20 text-emerald-600 dark:text-emerald-300' : 'bg-red-500/20 text-red-600 dark:text-red-300'
                                  }`}>{r.status}</span>
                                )}
                              </div>
                            </div>
                          ))
                      )}
                    </div>
                  </div>
                )}
              </div>
            )}
          </main>

          {/* Mobile Bottom Navigation Bar (Admin only) */}
          {isAdminUnlocked && (
            <nav className={`md:hidden fixed bottom-0 left-0 right-0 z-30 border-t backdrop-blur-md grid grid-cols-5 px-1 py-1.5 ${isDark ? 'bg-slate-950/90 border-slate-800' : 'bg-white/95 border-slate-200'}`}>
              {[
                { id: 'Today', label: 'Today' },
                { id: 'Roster', label: 'Roster' },
                { id: 'Plan', label: 'Plan' },
                { id: 'Holidays', label: 'Hol.' },
                { id: 'Requests', label: 'Req.' }
              ].map((t) => (
                <button
                  key={t.id}
                  type="button"
                  onClick={() => setActiveTab(t.id)}
                  className={`py-1.5 rounded-xl text-[11px] font-extrabold transition ${
                    activeTab === t.id ? 'bg-indigo-600 text-white' : (isDark ? 'text-slate-400' : 'text-slate-600')
                  }`}
                >
                  {t.label}
                </button>
              ))}
            </nav>
          )}

          {/* Subtle Footer */}
          <footer className={`border-t py-4 px-4 text-center text-[11px] ${isDark ? 'border-slate-800/80 text-slate-500' : 'border-slate-200/80 text-slate-500'}`}>
            VCIP Roster All-in-One · Time zone: IST (UTC+5:30) · Maker / Checker / Leave Tracker
          </footer>

          {/* =================================================================
              MODALS (1–9)
              ================================================================= */}

          {/* 1. Admin Unlock Modal */}
          {showUnlockModal && (
            <div className="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4" onClick={() => setShowUnlockModal(false)}>
              <form onSubmit={handleUnlockSubmit} onClick={(e) => e.stopPropagation()} className={`max-w-sm w-full rounded-3xl border p-6 space-y-4 shadow-2xl ${isDark ? 'bg-slate-900 border-slate-700' : 'bg-white border-slate-200'}`}>
                <div>
                  <h3 className="text-xl font-extrabold">Admin Unlock</h3>
                  <p className="text-xs opacity-70 mt-0.5">Select an Admin account and enter the shared passcode.</p>
                </div>
                <div className="space-y-1">
                  <label className="block text-xs font-bold">Admin Account</label>
                  <select value={unlockAdminKey} onChange={(e) => setUnlockAdminKey(e.target.value)} className={`w-full px-3 py-2.5 rounded-xl border text-xs font-bold ${inputCls}`}>
                    {adminAgents.map((a) => (
                      <option key={getAgentKey(a)} value={getAgentKey(a)}>
                        {a.empName} ({a.empId}){a.inRoster === false ? ' — Off-Roster' : ''}
                      </option>
                    ))}
                  </select>
                </div>
                <div className="space-y-1">
                  <label className="block text-xs font-bold">Shared Admin Passcode</label>
                  <div className="relative">
                    <input
                      type={unlockShowPass ? 'text' : 'password'}
                      value={unlockPassInput}
                      onChange={(e) => { setUnlockPassInput(e.target.value); if (unlockError) setUnlockError(''); }}
                      placeholder="Enter passcode"
                      className={`w-full pl-3 pr-14 py-2.5 rounded-xl border text-xs font-bold ${inputCls}`}
                    />
                    <button type="button" onClick={() => setUnlockShowPass((v) => !v)} className="absolute right-2.5 top-1/2 -translate-y-1/2 text-[11px] font-bold opacity-70 hover:opacity-100">
                      {unlockShowPass ? 'Hide' : 'Show'}
                    </button>
                  </div>
                </div>
                {unlockError && <div className="text-xs font-bold text-red-500">{unlockError}</div>}
                <div className="flex justify-end gap-2 pt-1">
                  <button type="button" onClick={() => setShowUnlockModal(false)} className={`px-4 py-2 rounded-xl border text-xs font-bold ${btnSec}`}>Cancel</button>
                  <button type="submit" className="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-extrabold">Unlock</button>
                </div>
              </form>
            </div>
          )}

          {/* 2. Change Shared Passcode Modal */}
          {showPasscodeModal && (
            <div className="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4" onClick={() => setShowPasscodeModal(false)}>
              <form
                onSubmit={(e) => {
                  e.preventDefault();
                  if (newPassInput.trim().length < 4) { showToast('Passcode must be at least 4 characters.'); return; }
                  setSharedPasscode(newPassInput.trim());
                  setShowPasscodeModal(false);
                  showToast('Updated shared Admin passcode.');
                }}
                onClick={(e) => e.stopPropagation()}
                className={`max-w-sm w-full rounded-3xl border p-6 space-y-4 shadow-2xl ${isDark ? 'bg-slate-900 border-slate-700' : 'bg-white border-slate-200'}`}
              >
                <h3 className="text-lg font-extrabold">Change Shared Admin Passcode</h3>
                <div className="relative">
                  <input type={showNewPass ? 'text' : 'password'} value={newPassInput} onChange={(e) => setNewPassInput(e.target.value)} className={`w-full pl-3 pr-14 py-2.5 rounded-xl border text-xs font-bold ${inputCls}`} />
                  <button type="button" onClick={() => setShowNewPass((v) => !v)} className="absolute right-2.5 top-1/2 -translate-y-1/2 text-[11px] font-bold opacity-70">{showNewPass ? 'Hide' : 'Show'}</button>
                </div>
                <div className="flex justify-end gap-2">
                  <button type="button" onClick={() => setShowPasscodeModal(false)} className={`px-4 py-2 rounded-xl border text-xs font-bold ${btnSec}`}>Cancel</button>
                  <button type="submit" className="px-4 py-2 rounded-xl bg-indigo-600 text-white text-xs font-extrabold">Save Passcode</button>
                </div>
              </form>
            </div>
          )}

          {/* 3. Team & Admins Modal */}
          {showMembersModal && (
            <div className="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4" onClick={() => setShowMembersModal(false)}>
              <div onClick={(e) => e.stopPropagation()} className={`max-w-4xl w-full max-h-[90vh] overflow-y-auto nice-scroll rounded-3xl border p-5 sm:p-6 space-y-4 shadow-2xl ${isDark ? 'bg-slate-900 border-slate-700' : 'bg-white border-slate-200'}`}>
                <div className="flex flex-wrap items-start justify-between gap-2">
                  <div>
                    <h3 className="text-lg sm:text-xl font-extrabold">Team &amp; Admins ({agents.length})</h3>
                    <p className="text-xs opacity-70">Manage work emails (for private sign-in), Admin rights, and In-Roster visibility.</p>
                  </div>
                  <div className="flex flex-wrap items-center gap-1.5">
                    <button type="button" onClick={handleRestoreDefaultEmails} className="px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-extrabold">Auto-Fill Missing Emails</button>
                    <button type="button" onClick={() => { setShowMembersModal(false); setPublishError(''); setShowPublishModal(true); }} className="px-3 py-1.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-extrabold">Publish to Team</button>
                    <button type="button" onClick={handleCopyTeamShareLink} className={`px-3 py-1.5 rounded-xl border text-xs font-bold ${btnSec}`}>Copy Team Link</button>
                    <button type="button" onClick={() => setShowMembersModal(false)} className={`px-3 py-1.5 rounded-xl border text-xs font-bold ${btnSec}`}>Close</button>
                  </div>
                </div>

                <div className="space-y-2">
                  {agents.map((a) => {
                    const k = getAgentKey(a);
                    const emailMissing = !a.email || !isValidEmail(a.email);
                    return (
                      <div key={k} className={`rounded-2xl border p-3 flex flex-wrap items-center gap-2 text-xs ${emailMissing ? (isDark ? 'bg-amber-500/10 border-amber-500/35' : 'bg-amber-50 border-amber-200') : (isDark ? 'bg-slate-950/50 border-slate-800' : 'bg-slate-50 border-slate-200')}`}>
                        <MemberAvatar name={a.empName} seed={k} sizeCls="w-8 h-8 text-[10px]" />
                        <div className="min-w-[140px]">
                          <div className="font-extrabold">{a.empName}</div>
                          <div className="text-[10px] opacity-60">{a.empId}</div>
                        </div>
                        <input
                          type="email"
                          value={a.email || ''}
                          placeholder="email@razorpay.com"
                          onChange={(e) => handleUpdateMember(k, { email: normalizeEmail(e.target.value) })}
                          className={`flex-1 min-w-[190px] px-2.5 py-1.5 rounded-xl border font-semibold ${inputCls}`}
                        />
                        <label className="inline-flex items-center gap-1 font-bold cursor-pointer">
                          <input type="checkbox" checked={Boolean(a.isAdmin)} onChange={(e) => handleUpdateMember(k, { isAdmin: e.target.checked })} />
                          <span>Admin</span>
                        </label>
                        <label className="inline-flex items-center gap-1 font-bold cursor-pointer">
                          <input type="checkbox" checked={a.inRoster !== false} onChange={(e) => handleUpdateMember(k, { inRoster: e.target.checked })} />
                          <span>In Roster</span>
                        </label>
                        <button type="button" onClick={() => handleDeleteMember(k)} className="px-2 py-1 rounded-lg border border-red-500/35 text-red-500 font-bold hover:bg-red-500/10">
                          Remove
                        </button>
                      </div>
                    );
                  })}
                </div>

                <form onSubmit={handleAddMember} className={`rounded-2xl border p-4 space-y-3 text-xs ${isDark ? 'bg-slate-950/40 border-slate-800' : 'bg-slate-50/70 border-slate-200'}`}>
                  <div className="font-extrabold">Add New Member</div>
                  <div className="grid grid-cols-1 sm:grid-cols-3 gap-2">
                    <input type="text" value={newMemId} onChange={(e) => setNewMemId(e.target.value)} placeholder="Emp ID (e.g., RZP9001)" className={`px-3 py-2 rounded-xl border ${inputCls}`} />
                    <input type="text" value={newMemName} onChange={(e) => setNewMemName(e.target.value)} placeholder="Full Name" className={`px-3 py-2 rounded-xl border ${inputCls}`} />
                    <input type="email" value={newMemEmail} onChange={(e) => setNewMemEmail(e.target.value)} placeholder="email@razorpay.com" className={`px-3 py-2 rounded-xl border ${inputCls}`} />
                  </div>
                  <div className="flex flex-wrap items-center justify-between gap-2">
                    <div className="flex items-center gap-4">
                      <label className="inline-flex items-center gap-1.5 font-bold cursor-pointer">
                        <input type="checkbox" checked={newMemIsAdmin} onChange={(e) => setNewMemIsAdmin(e.target.checked)} />
                        <span>Admin Access</span>
                      </label>
                      <label className="inline-flex items-center gap-1.5 font-bold cursor-pointer">
                        <input type="checkbox" checked={newMemInRoster} onChange={(e) => setNewMemInRoster(e.target.checked)} />
                        <span>Show in Roster</span>
                      </label>
                    </div>
                    <button type="submit" className="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-extrabold">+ Add Member</button>
                  </div>
                </form>
              </div>
            </div>
          )}

          {/* 4. Add Roster Data & Sheet Sync Modal */}
          {showDataModal && (
            <div className="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4" onClick={() => setShowDataModal(false)}>
              <div onClick={(e) => e.stopPropagation()} className={`max-w-3xl w-full max-h-[90vh] overflow-y-auto nice-scroll rounded-3xl border p-5 sm:p-6 space-y-4 shadow-2xl ${isDark ? 'bg-slate-900 border-slate-700' : 'bg-white border-slate-200'}`}>
                <div className="flex items-start justify-between gap-2">
                  <div>
                    <h3 className="text-lg sm:text-xl font-extrabold">Add Roster Data &amp; Sheet Sync</h3>
                    <p className="text-xs opacity-70">Bulk fill shifts, paste directly from Google Sheets / Excel, or link a live published CSV.</p>
                  </div>
                  <button type="button" onClick={() => setShowDataModal(false)} className={`px-3 py-1 rounded-xl border text-xs font-bold ${btnSec}`}>Close</button>
                </div>

                <div className={`inline-flex p-1 rounded-xl border ${isDark ? 'bg-slate-950/60 border-slate-800' : 'bg-slate-100 border-slate-200'}`}>
                  {[
                    { id: 'bulk', label: 'Bulk Fill' },
                    { id: 'paste', label: 'Paste from Sheet' },
                    { id: 'sheet', label: 'Sheet Sync' }
                  ].map((tb) => (
                    <button key={tb.id} type="button" onClick={() => setDataModalTab(tb.id)} className={`px-3 py-1.5 rounded-lg text-xs font-extrabold ${dataModalTab === tb.id ? 'bg-indigo-600 text-white' : ''}`}>
                      {tb.label}
                    </button>
                  ))}
                </div>

                {dataModalTab === 'bulk' && (
                  <div className="space-y-3 text-xs">
                    <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2">
                      <div className="space-y-1">
                        <label className="font-bold">From Date</label>
                        <input type="date" value={bulkFromIso} onChange={(e) => setBulkFromIso(e.target.value)} className={`w-full px-2.5 py-2 rounded-xl border ${inputCls}`} />
                      </div>
                      <div className="space-y-1">
                        <label className="font-bold">To Date</label>
                        <input type="date" value={bulkToIso} onChange={(e) => setBulkToIso(e.target.value)} className={`w-full px-2.5 py-2 rounded-xl border ${inputCls}`} />
                      </div>
                      <div className="space-y-1">
                        <label className="font-bold">Days Filter</label>
                        <select value={bulkDayFilter} onChange={(e) => setBulkDayFilter(e.target.value)} className={`w-full px-2.5 py-2 rounded-xl border font-bold ${inputCls}`}>
                          <option value="ALL">All Days</option>
                          <option value="WEEKDAY">Mon–Fri Only</option>
                          <option value="WEEKEND">Sat &amp; Sun Only</option>
                        </select>
                      </div>
                      <div className="space-y-1">
                        <label className="font-bold">Shift Code</label>
                        <select value={bulkShiftCode} onChange={(e) => setBulkShiftCode(e.target.value)} className={`w-full px-2.5 py-2 rounded-xl border font-bold ${inputCls}`}>
                          {SHIFT_CODES_ORDER.map((sc) => <option key={sc} value={sc}>{sc} — {SHIFT_META[sc].label}</option>)}
                          <option value="">(Clear Cells)</option>
                        </select>
                      </div>
                    </div>

                    <div className={`rounded-2xl border p-3 space-y-2 ${isDark ? 'bg-slate-950/40 border-slate-800' : 'bg-slate-50 border-slate-200'}`}>
                      <div className="flex flex-wrap items-center justify-between gap-2">
                        <span className="font-extrabold">Select Agents ({bulkSelectedKeys.length}/{rosterAgents.length})</span>
                        <div className="flex gap-2">
                          <button type="button" onClick={() => setBulkSelectedKeys(rosterAgents.map((a) => getAgentKey(a)))} className="text-indigo-500 font-bold hover:underline">All</button>
                          <button type="button" onClick={() => setBulkSelectedKeys([])} className="text-slate-500 font-bold hover:underline">None</button>
                        </div>
                      </div>
                      <div className="flex flex-wrap gap-2">
                        {rosterAgents.map((a) => {
                          const k = getAgentKey(a);
                          const checked = bulkSelectedKeys.includes(k);
                          return (
                            <label key={k} className={`px-2.5 py-1 rounded-xl border font-bold cursor-pointer inline-flex items-center gap-1.5 ${checked ? 'bg-indigo-600 text-white border-indigo-600' : btnSec}`}>
                              <input
                                type="checkbox"
                                checked={checked}
                                onChange={(e) => setBulkSelectedKeys((prev) => e.target.checked ? [...prev, k] : prev.filter((x) => x !== k))}
                                className="hidden"
                              />
                              <span>{a.empName}</span>
                            </label>
                          );
                        })}
                      </div>
                    </div>

                    <label className="inline-flex items-center gap-2 font-bold cursor-pointer">
                      <input type="checkbox" checked={bulkOnlyEmpty} onChange={(e) => setBulkOnlyEmpty(e.target.checked)} />
                      <span>Only fill blank cells (keep existing shifts)</span>
                    </label>

                    <div>
                      <button type="button" onClick={handleApplyBulkFill} className="px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-extrabold">
                        Apply Bulk Fill
                      </button>
                    </div>
                  </div>
                )}

                {dataModalTab === 'paste' && (
                  <div className="space-y-3 text-xs">
                    <div className={`rounded-2xl border px-3.5 py-2.5 text-[11px] font-medium flex flex-wrap items-center justify-between gap-2 ${isDark ? 'bg-sky-500/10 border-sky-500/30 text-sky-200' : 'bg-sky-50 border-sky-200 text-sky-900'}`}>
                      <span>Pasted shifts are saved in <strong>this browser only</strong>. Click <strong>Publish to Team</strong> after applying so every teammate automatically sees them on GitHub Pages.</span>
                      <button type="button" onClick={() => { setShowDataModal(false); setPublishError(''); setShowPublishModal(true); }} className="px-2.5 py-1 rounded-lg bg-indigo-600 text-white font-extrabold shrink-0">Publish to Team</button>
                    </div>

                    <div className="flex flex-wrap items-center gap-3">
                      <div className="flex items-center gap-2">
                        <label className="font-bold">Date Format:</label>
                        <select value={pasteDateOrder} onChange={(e) => setPasteDateOrder(e.target.value)} className={`px-2.5 py-1.5 rounded-xl border font-bold ${inputCls}`}>
                          <option value="AUTO">Auto (detect whole row)</option>
                          <option value="DMY">DD/MM/YYYY</option>
                          <option value="MDY">MM/DD/YYYY</option>
                        </select>
                      </div>
                      <button type="button" onClick={() => fileInputRef.current && fileInputRef.current.click()} className={`px-3 py-1.5 rounded-xl border font-bold ${btnSec}`}>
                        Upload CSV / TSV File
                      </button>
                      <label className="inline-flex items-center gap-1.5 font-bold cursor-pointer">
                        <input type="checkbox" checked={pasteExactMatch} onChange={(e) => setPasteExactMatch(e.target.checked)} />
                        <span>Exact match (clear blank / &quot;-&quot; cells)</span>
                      </label>
                    </div>

                    <textarea
                      rows={6}
                      value={pasteRawText}
                      onChange={(e) => setPasteRawText(e.target.value)}
                      placeholder="Paste cells copied directly from Google Sheets or Excel (Matrix, Transposed, or Vertical format)…"
                      className={`w-full p-3 rounded-2xl border font-mono text-[11px] ${inputCls}`}
                    />

                    {pastePreview && (() => {
                      const todayPreviewItems = rosterAgents
                        .map((ag) => {
                          const k = getAgentKey(ag);
                          const upd = pastePreview.updates && pastePreview.updates[k] && pastePreview.updates[k][istNow.iso];
                          const clr = pasteExactMatch && pastePreview.clears && pastePreview.clears[k] && pastePreview.clears[k].includes(istNow.iso);
                          if (!upd && !clr) return null;
                          return `${ag.empName.split(' ')[0]}: ${upd || 'blank'}`;
                        })
                        .filter(Boolean);
                      return (
                        <div className={`rounded-2xl border p-3 space-y-1 text-[11px] ${pastePreview.matchedCells > 0 ? (isDark ? 'bg-emerald-500/10 border-emerald-500/30 text-emerald-200' : 'bg-emerald-50 border-emerald-200 text-emerald-900') : (isDark ? 'bg-amber-500/10 border-amber-500/30 text-amber-200' : 'bg-amber-50 border-amber-200 text-amber-900')}`}>
                          <div className="font-extrabold">
                            Detected {pastePreview.format} · {pastePreview.matchedCells} shift(s)
                            {pasteExactMatch && pastePreview.clearedCells > 0 ? ` · ${pastePreview.clearedCells} blank/- cleared` : ''}
                            {` · ${pastePreview.matchedAgents.length} agent(s) · ${pastePreview.dates.length} day(s) · Order: ${pastePreview.detectedDateOrder}`}
                          </div>
                          {pastePreview.dates.length > 0 && (
                            <div>Range: {formatIsoToDmy(pastePreview.dates[0])} – {formatIsoToDmy(pastePreview.dates[pastePreview.dates.length - 1])}</div>
                          )}
                          {todayPreviewItems.length > 0 && (
                            <div className="font-bold">Check Today ({istNow.dmy}): {todayPreviewItems.join(' · ')}</div>
                          )}
                          {pastePreview.warnings.length > 0 && <div className="font-semibold text-amber-700 dark:text-amber-300">Warning: {pastePreview.warnings.join(' | ')}</div>}
                          {pastePreview.unmatchedAgents.length > 0 && <div>Unmatched row(s): {pastePreview.unmatchedAgents.join(', ')}</div>}
                          {pastePreview.unparsedHeaders.length > 0 && <div>Unparsed header(s): {pastePreview.unparsedHeaders.join(', ')}</div>}
                          {pastePreview.unrecognizedCodes.length > 0 && <div>Unrecognized code(s): {pastePreview.unrecognizedCodes.join(', ')}</div>}
                          {pastePreview.skippedOffRoster.length > 0 && <div>Skipped Off-Roster: {pastePreview.skippedOffRoster.join(', ')}</div>}
                        </div>
                      );
                    })()}

                    <div className="flex flex-wrap gap-2">
                      <button
                        type="button"
                        onClick={() => {
                          if (handleApplySpreadsheetText(pasteRawText, pasteDateOrder, 'Pasted Sheet', { exactMatch: pasteExactMatch })) {
                            setPasteRawText('');
                            setShowDataModal(false);
                          }
                        }}
                        className="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold"
                      >
                        Apply Pasted Roster
                      </button>
                      <button type="button" onClick={() => setPasteRawText('')} className={`px-3 py-2 rounded-xl border font-bold ${btnSec}`}>Clear</button>
                    </div>
                  </div>
                )}

                {dataModalTab === 'sheet' && (
                  <div className="space-y-3 text-xs">
                    <p className="opacity-80">
                      In Google Sheets, go to <strong>File → Share → Publish to web → CSV</strong>, copy the link, and paste it below.
                    </p>
                    <input type="url" value={sheetUrl} onChange={(e) => setSheetUrl(e.target.value)} placeholder="https://docs.google.com/spreadsheets/d/.../pub?output=csv" className={`w-full px-3 py-2.5 rounded-xl border font-semibold ${inputCls}`} />
                    <label className="inline-flex items-center gap-2 font-bold cursor-pointer">
                      <input type="checkbox" checked={autoSync} onChange={(e) => setAutoSync(e.target.checked)} />
                      <span>5-min Background Auto-Sync while open</span>
                    </label>
                    <div className="flex flex-wrap gap-2">
                      <button type="button" disabled={isSyncing} onClick={() => handleSyncSheet()} className="px-4 py-2 rounded-xl bg-indigo-600 text-white font-extrabold">
                        {isSyncing ? 'Syncing…' : 'Sync Sheet Now'}
                      </button>
                      <button type="button" onClick={() => { setShowDataModal(false); setPublishError(''); setShowPublishModal(true); }} className="px-3.5 py-2 rounded-xl bg-violet-600 hover:bg-violet-500 text-white font-extrabold">
                        Publish to Team (GitHub)
                      </button>
                      <button type="button" onClick={handleCopyTeamShareLink} className="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold">
                        Copy Team Share Link
                      </button>
                    </div>
                    <div className="flex flex-wrap gap-2 pt-2 border-t border-slate-200 dark:border-slate-800">
                      <button type="button" onClick={handleExportMonthCsv} className={`px-3 py-1.5 rounded-xl border font-bold ${btnSec}`}>Download Month CSV</button>
                      <button type="button" onClick={handleCopyMonthTemplate} className={`px-3 py-1.5 rounded-xl border font-bold ${btnSec}`}>Copy Month TSV Template</button>
                    </div>
                  </div>
                )}
              </div>
            </div>
          )}

          {/* 5. Dashboard Logo Modal */}
          {logoModalOpen && (
            <div className="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4" onClick={() => setLogoModalOpen(false)}>
              <div onClick={(e) => e.stopPropagation()} className={`max-w-sm w-full rounded-3xl border p-6 space-y-4 shadow-2xl ${isDark ? 'bg-slate-900 border-slate-700' : 'bg-white border-slate-200'}`}>
                <h3 className="text-lg font-extrabold">Dashboard Logo</h3>
                <input type="url" value={logoUrlDraft} onChange={(e) => setLogoUrlDraft(e.target.value)} placeholder="https://.../logo.png" className={`w-full px-3 py-2 rounded-xl border text-xs ${inputCls}`} />
                <div className="flex flex-wrap gap-2">
                  <button type="button" onClick={() => { setLogoData(logoUrlDraft.trim()); setLogoModalOpen(false); showToast('Updated logo.'); }} className="px-4 py-2 rounded-xl bg-indigo-600 text-white text-xs font-extrabold">Save URL</button>
                  <button type="button" onClick={() => logoInputRef.current && logoInputRef.current.click()} className={`px-3 py-2 rounded-xl border text-xs font-bold ${btnSec}`}>Upload Image</button>
                  <button type="button" onClick={() => { setLogoData(''); setLogoUrlDraft(''); setLogoModalOpen(false); }} className={`px-3 py-2 rounded-xl border text-xs font-bold ${btnSec}`}>Reset</button>
                </div>
              </div>
            </div>
          )}

          {/* 6. Leave / Swap Request Modal */}
          {showRequestModal && (
            <div className="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4" onClick={() => setShowRequestModal(false)}>
              <form onSubmit={handleSubmitRequest} onClick={(e) => e.stopPropagation()} className={`max-w-md w-full rounded-3xl border p-6 space-y-4 shadow-2xl ${isDark ? 'bg-slate-900 border-slate-700' : 'bg-white border-slate-200'}`}>
                <h3 className="text-lg font-extrabold">Submit {reqType} Request</h3>
                <div className="grid grid-cols-3 gap-2 text-xs">
                  {['SL', 'PL', 'Swap'].map((t) => (
                    <button key={t} type="button" onClick={() => setReqType(t)} className={`py-2 rounded-xl border font-extrabold ${reqType === t ? (t === 'SL' ? 'bg-red-600 text-white border-red-600' : t === 'PL' ? 'bg-yellow-400 text-yellow-950 border-yellow-500' : 'bg-indigo-600 text-white border-indigo-600') : btnSec}`}>
                      {t}
                    </button>
                  ))}
                </div>
                <div className="grid grid-cols-2 gap-2 text-xs">
                  <div className="space-y-1">
                    <label className="font-bold">From</label>
                    <input type="date" value={reqFromIso} onChange={(e) => setReqFromIso(e.target.value)} className={`w-full px-2.5 py-2 rounded-xl border ${inputCls}`} />
                  </div>
                  <div className="space-y-1">
                    <label className="font-bold">To</label>
                    <input type="date" value={reqToIso} onChange={(e) => setReqToIso(e.target.value)} className={`w-full px-2.5 py-2 rounded-xl border ${inputCls}`} />
                  </div>
                </div>
                {reqType === 'Swap' && (
                  <div className="space-y-1 text-xs">
                    <label className="font-bold">Swap With</label>
                    <select value={reqSwapWithKey} onChange={(e) => setReqSwapWithKey(e.target.value)} className={`w-full px-3 py-2 rounded-xl border font-bold ${inputCls}`}>
                      <option value="">Select teammate…</option>
                      {rosterAgents.map((a) => <option key={getAgentKey(a)} value={getAgentKey(a)}>{a.empName} ({a.empId})</option>)}
                    </select>
                  </div>
                )}
                <div className="space-y-1 text-xs">
                  <label className="font-bold">Reason / Note</label>
                  <textarea rows={2} value={reqReason} onChange={(e) => setReqReason(e.target.value)} placeholder="Optional note…" className={`w-full p-2.5 rounded-xl border ${inputCls}`} />
                </div>
                <div className="flex justify-end gap-2">
                  <button type="button" onClick={() => setShowRequestModal(false)} className={`px-4 py-2 rounded-xl border text-xs font-bold ${btnSec}`}>Cancel</button>
                  <button type="submit" className="px-4 py-2 rounded-xl bg-indigo-600 text-white text-xs font-extrabold">Submit Request</button>
                </div>
              </form>
            </div>
          )}

          {/* 7. Agent Date-Only Modal (Admin quick inspect) */}
          {activeDateAgent && (
            <div className="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4" onClick={() => setActiveDateAgent(null)}>
              <div onClick={(e) => e.stopPropagation()} className={`max-w-4xl w-full max-h-[90vh] overflow-y-auto nice-scroll rounded-3xl border p-5 sm:p-6 space-y-4 shadow-2xl ${isDark ? 'bg-slate-900 border-slate-700' : 'bg-white border-slate-200'}`}>
                <div className="flex justify-end">
                  <button type="button" onClick={() => setActiveDateAgent(null)} className={`px-3 py-1 rounded-xl border text-xs font-bold ${btnSec}`}>Close</button>
                </div>
                <AgentDateOnlyPanel
                  agent={activeDateAgent}
                  cells={cells}
                  monthLabel={selectedMonthLabel}
                  monthIsos={selectedMonthIsos}
                  yearIsos={selectedYearAllIsos}
                  year={selectedYear}
                  isDark={isDark}
                />
              </div>
            </div>
          )}

          {/* 8. Holiday Schedule Agents Modal */}
          {activeHolidayModal && (() => {
            const holCode = activeHolidayModal.type === 'OH' ? 'OH' : 'MH';
            const holDt = parseIsoUtc(activeHolidayModal.iso);
            const draftCounts = { maker: 0, checker: 0, hol: 0, wo: 0 };
            rosterAgents.forEach((a) => {
              const c = String(holDraftAssignments[getAgentKey(a)] || '').toUpperCase();
              if (c === 'M' || c === 'P') draftCounts.maker++;
              else if (c === 'C') draftCounts.checker++;
              else if (c === 'MH' || c === 'OH') draftCounts.hol++;
              else if (c === 'WO') draftCounts.wo++;
            });
            return (
              <div className="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4" onClick={() => setActiveHolidayModal(null)}>
                <div onClick={(e) => e.stopPropagation()} className={`max-w-xl w-full max-h-[90vh] overflow-y-auto nice-scroll rounded-3xl border p-5 sm:p-6 space-y-4 shadow-2xl ${isDark ? 'bg-slate-900 border-slate-700' : 'bg-white border-slate-200'}`}>
                  <div className="flex items-start justify-between gap-2">
                    <div>
                      <span className={`inline-flex px-2 py-0.5 rounded-full border text-[10px] font-extrabold ${
                        activeHolidayModal.type === 'OH'
                          ? 'bg-fuchsia-500/20 text-fuchsia-600 dark:text-fuchsia-300 border-fuchsia-400/50'
                          : 'bg-purple-500/20 text-purple-600 dark:text-purple-300 border-purple-400/50'
                      }`}>
                        {activeHolidayModal.type === 'OH' ? 'Optional Holiday (OH)' : 'Mandatory Holiday (MH)'}
                      </span>
                      <h3 className="text-lg sm:text-xl font-extrabold mt-1.5">{activeHolidayModal.name}</h3>
                      <p className="text-xs opacity-70 tabular-nums">{DAY_SHORT[holDt.getUTCDay()]}, {formatIsoToDmy(activeHolidayModal.iso)} · Assign working staff or holiday off.</p>
                    </div>
                    <button type="button" onClick={() => setActiveHolidayModal(null)} className={`px-3 py-1 rounded-xl border text-xs font-bold shrink-0 ${btnSec}`}>Close</button>
                  </div>

                  {/* Quick auto-staffing controls */}
                  <div className={`rounded-2xl border p-3 flex flex-wrap items-center gap-2 text-xs ${isDark ? 'bg-slate-950/50 border-slate-800' : 'bg-slate-50 border-slate-200'}`}>
                    <span className="font-extrabold">Quick Staff:</span>
                    <input
                      type="number"
                      min={0}
                      max={rosterAgents.length}
                      value={holAutoStaffHc}
                      onChange={(e) => setHolAutoStaffHc(Math.max(0, Math.min(rosterAgents.length, Number(e.target.value) || 0)))}
                      className={`w-14 px-2 py-1 rounded-lg border text-center font-extrabold ${inputCls}`}
                    />
                    <button type="button" onClick={() => handleApplyHolAutoStaff(holAutoStaffHc)} className="px-2.5 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold">
                      Auto-Staff Working
                    </button>
                    <button
                      type="button"
                      onClick={() => {
                        const allMap = {};
                        rosterAgents.forEach((a) => { allMap[getAgentKey(a)] = holCode; });
                        setHolDraftAssignments(allMap);
                      }}
                      className={`px-2.5 py-1.5 rounded-xl border font-bold ${btnSec}`}
                    >
                      All → {holCode}
                    </button>
                    <button
                      type="button"
                      onClick={() => {
                        const allMap = {};
                        rosterAgents.forEach((a) => { allMap[getAgentKey(a)] = 'WO'; });
                        setHolDraftAssignments(allMap);
                      }}
                      className={`px-2.5 py-1.5 rounded-xl border font-bold ${btnSec}`}
                    >
                      All → WO
                    </button>
                  </div>

                  {/* Per-agent shift assignment list */}
                  <div className="space-y-2">
                    {rosterAgents.map((a) => {
                      const k = getAgentKey(a);
                      const val = String(holDraftAssignments[k] || '').toUpperCase();
                      const meta = getShiftMeta(val);
                      const badgeCls = meta ? (isDark ? meta.badgeDark : meta.badgeLight) : inputCls;
                      return (
                        <div key={k} className={`rounded-2xl border px-3 py-2 flex items-center justify-between gap-2 text-xs ${isDark ? 'bg-slate-950/40 border-slate-800' : 'bg-white border-slate-200'}`}>
                          <div className="flex items-center gap-2.5 min-w-0">
                            <MemberAvatar name={a.empName} seed={k} sizeCls="w-8 h-8 text-[10px]" />
                            <div className="min-w-0">
                              <div className="font-extrabold truncate">{a.empName}</div>
                              <div className="text-[10px] opacity-60">{a.empId}</div>
                            </div>
                          </div>
                          <select
                            aria-label={`Assign ${a.empName} on ${activeHolidayModal.name}`}
                            value={val}
                            onChange={(e) => setHolDraftAssignments((prev) => ({ ...prev, [k]: e.target.value }))}
                            className={`px-2.5 py-1.5 rounded-xl border text-xs font-extrabold ${badgeCls}`}
                          >
                            {SHIFT_CODES_ORDER.map((sc) => (
                              <option key={sc} value={sc}>{sc} — {SHIFT_META[sc].shortLabel}</option>
                            ))}
                            <option value="">— Blank</option>
                          </select>
                        </div>
                      );
                    })}
                  </div>

                  <div className={`rounded-2xl border px-3.5 py-2 flex flex-wrap items-center gap-3 text-[11px] font-extrabold ${isDark ? 'bg-slate-950/60 border-slate-800' : 'bg-slate-50 border-slate-200'}`}>
                    <span className="text-indigo-500">Working HC: {draftCounts.maker + draftCounts.checker}</span>
                    <span className="text-emerald-600 dark:text-emerald-300">M: {draftCounts.maker}</span>
                    <span className="text-amber-600 dark:text-amber-300">C: {draftCounts.checker}</span>
                    <span className="text-purple-600 dark:text-purple-300">{holCode}: {draftCounts.hol}</span>
                    <span>WO: {draftCounts.wo}</span>
                  </div>

                  <div className="flex justify-end gap-2 pt-1">
                    <button type="button" onClick={() => setActiveHolidayModal(null)} className={`px-4 py-2 rounded-xl border text-xs font-bold ${btnSec}`}>Cancel</button>
                    <button type="button" onClick={handleSaveHolidaySchedule} className="px-4 py-2 rounded-xl bg-purple-600 hover:bg-purple-500 text-white text-xs font-extrabold">Save Holiday Schedule</button>
                  </div>
                </div>
              </div>
            );
          })()}

          {/* 9. Publish to Team (GitHub Pages) Modal */}
          {showPublishModal && (() => {
            const totalCellsCount = Object.values(cells || {}).reduce((acc, m) => acc + (m ? Object.keys(m).length : 0), 0);
            return (
              <div className="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4" onClick={() => { setConfirmCacheReset(false); setShowPublishModal(false); }}>
                <div onClick={(e) => e.stopPropagation()} className={`max-w-lg w-full max-h-[90vh] overflow-y-auto nice-scroll rounded-3xl border p-5 sm:p-6 space-y-4 shadow-2xl ${isDark ? 'bg-slate-900 border-slate-700' : 'bg-white border-slate-200'}`}>
                  <div className="flex items-start justify-between gap-2">
                    <div>
                      <span className="inline-flex px-2 py-0.5 rounded-full bg-indigo-500/15 border border-indigo-500/35 text-indigo-600 dark:text-indigo-300 text-[10px] font-extrabold uppercase">GitHub Pages Sync</span>
                      <h3 className="text-lg sm:text-xl font-extrabold mt-1">Publish Roster to Team</h3>
                      <p className="text-xs opacity-70 mt-0.5">Embed your exact roster, emails, and holidays into <strong>index.html</strong> so every teammate sees the same data.</p>
                    </div>
                    <button type="button" onClick={() => { setConfirmCacheReset(false); setShowPublishModal(false); }} className={`px-3 py-1 rounded-xl border text-xs font-bold shrink-0 ${btnSec}`}>Close</button>
                  </div>

                  <div className={`rounded-2xl border p-3.5 grid grid-cols-3 gap-2 text-center text-xs ${isDark ? 'bg-slate-950/50 border-slate-800' : 'bg-slate-50 border-slate-200'}`}>
                    <div>
                      <div className="text-[10px] font-bold opacity-65">Roster Agents</div>
                      <div className="text-lg font-extrabold text-indigo-500 tabular-nums">{rosterAgents.length}</div>
                    </div>
                    <div>
                      <div className="text-[10px] font-bold opacity-65">Shift Cells</div>
                      <div className="text-lg font-extrabold text-emerald-500 tabular-nums">{totalCellsCount}</div>
                    </div>
                    <div>
                      <div className="text-[10px] font-bold opacity-65">Holidays</div>
                      <div className="text-lg font-extrabold text-purple-500 tabular-nums">{holidays.length}</div>
                    </div>
                  </div>

                  <ol className={`rounded-2xl border p-3.5 space-y-1.5 text-[11px] list-decimal list-inside ${isDark ? 'bg-slate-950/40 border-slate-800 text-slate-300' : 'bg-indigo-50/60 border-indigo-200/80 text-slate-700'}`}>
                    <li>Click <strong>Download Updated index.html</strong> below (from your live site).</li>
                    <li>Rename it to exact <strong>index.html</strong> if your computer adds <strong>(1)</strong>.</li>
                    <li>On GitHub, replace <strong>index.html</strong> (NOT README.md) and click <strong>Commit changes</strong>.</li>
                  </ol>

                  {publishError && (
                    <div className="rounded-xl border border-amber-500/40 bg-amber-500/10 px-3 py-2 text-[11px] font-bold text-amber-700 dark:text-amber-300">
                      {publishError}
                    </div>
                  )}

                  <div className="flex flex-wrap gap-2 pt-1">
                    <button
                      type="button"
                      disabled={isPublishing}
                      onClick={handleDownloadPublishedIndexHtml}
                      className="flex-1 min-w-[200px] py-2.5 px-4 rounded-xl bg-gradient-to-r from-indigo-600 to-emerald-600 hover:brightness-110 text-white text-xs font-extrabold shadow-md"
                    >
                      {isPublishing ? 'Building index.html…' : '⬇ Download Updated index.html'}
                    </button>
                    <button
                      type="button"
                      onClick={handleCopySnapshotTag}
                      className={`py-2.5 px-4 rounded-xl border text-xs font-extrabold ${btnSec}`}
                    >
                      {publishCopied ? 'Copied Line!' : 'Copy Snapshot Line'}
                    </button>
                  </div>

                  <div className={`pt-3 border-t flex flex-wrap items-center justify-between gap-2 text-[11px] ${isDark ? 'border-slate-800 text-slate-400' : 'border-slate-100 text-slate-500'}`}>
                    {!confirmCacheReset ? (
                      <>
                        <span>Local browser data got scrambled?</span>
                        <button type="button" onClick={() => setConfirmCacheReset(true)} className="font-extrabold text-amber-600 dark:text-amber-400 hover:underline">
                          Reset to Published Roster
                        </button>
                      </>
                    ) : (
                      <>
                        <span className="font-bold text-amber-700 dark:text-amber-300">Replace local cache with the clean published roster?</span>
                        <div className="flex items-center gap-1.5">
                          <button type="button" onClick={() => { handleResetToPublishedDefaults(); setShowPublishModal(false); }} className="px-2.5 py-1 rounded-lg bg-amber-500 text-white font-extrabold">Confirm Reset</button>
                          <button type="button" onClick={() => setConfirmCacheReset(false)} className={`px-2.5 py-1 rounded-lg border font-bold ${btnSec}`}>Cancel</button>
                        </div>
                      </>
                    )}
                  </div>
                </div>
              </div>
            );
          })()}

          {/* Hidden File Inputs */}
          <input ref={fileInputRef} type="file" accept=".csv,.tsv,.txt" onChange={handleUploadCsvFile} className="hidden" />
          <input ref={logoInputRef} type="file" accept="image/*" onChange={handleUploadLogoFile} className="hidden" />
          <input ref={icsInputRef} type="file" accept=".ics,text/calendar" onChange={handleUploadIcsFile} className="hidden" />

          {/* Floating Toast Notification */}
          {toastMsg && (
            <div role="status" className="fixed bottom-16 md:bottom-5 right-4 z-50 max-w-sm rounded-2xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 px-4 py-2.5 text-xs font-extrabold shadow-2xl border border-slate-700/40 dark:border-slate-200">
              {toastMsg}
            </div>
          )}
        </div>
      );
    }

    // Mount cleanly with Error Boundary
    const rootEl = document.getElementById('root');
    if (rootEl) {
      ReactDOM.createRoot(rootEl).render(
        <DashboardErrorBoundary>
          <App />
        </DashboardErrorBoundary>
      );
    }
  </script>
</body>
</html>
