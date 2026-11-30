<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Chelsea FC Shirt Locker — Collection Tracker</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;600&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            chelsea: {
              blue: '#034694',
              dark: '#022B5B',
              light: '#EBF3FC',
              gold: '#DBA111',
              red: '#EE242C'
            }
          }
        }
      }
    };
  </script>
  <style>
    /* Custom scrollbar & Sprite Locker inspired tactile micro-interactions */
    body {
      background-color: #F8FAFC;
      color: #0F172A;
      -webkit-font-smoothing: antialiased;
    }

    /* Hide scrollbar on horizontal filter strips while preserving scroll */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Sprite Locker silhouette/uncollected treatment when Silhouette Mode is active */
    .silhouette-active .shirt-card[data-owned="false"] .shirt-photo-img {
      filter: grayscale(100%) contrast(85%) opacity(0.42);
      transition: filter 0.25s ease, transform 0.25s ease;
    }
    .silhouette-active .shirt-card[data-owned="false"]:hover .shirt-photo-img {
      filter: grayscale(45%) contrast(95%) opacity(0.78);
    }
    .shirt-card[data-owned="true"] .shirt-photo-img {
      filter: grayscale(0%) opacity(1);
      transition: filter 0.25s ease, transform 0.25s ease;
    }

    /* Drag-over visual state for photo upload dropzones */
    .drop-active {
      border-color: #034694 !important;
      background-color: #EBF3FC !important;
    }

    /* Subtle pop animation when toggling owned state */
    @keyframes collectPop {
      0% { transform: scale(1); }
      45% { transform: scale(0.97); }
      100% { transform: scale(1); }
    }
    .animate-collect {
      animation: collectPop 0.22s cubic-bezier(0.22, 1, 0.36, 1);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col silhouette-active">

  <!-- =====================================================================
       STICKY HEADER: Brand, Global Progress Bar, Search & Filter Pills
       ===================================================================== -->
  <header class="sticky top-0 z-30 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-2xs">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-3.5 pb-3">
      <!-- Top Row: Brand Title + Overall Progress + Utility Buttons -->
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
        <!-- Brand & Progress -->
        <div class="flex flex-wrap items-center justify-between lg:justify-start gap-4">
          <div class="flex items-center gap-2.5">
            <!-- Minimalist Geometric Locker Badge -->
            <div class="w-9 h-9 rounded-lg bg-chelsea-blue text-white flex items-center justify-center font-extrabold text-sm tracking-tight shadow-xs">
              CFC
            </div>
            <div>
              <div class="flex items-center gap-2">
                <h1 class="text-base sm:text-lg font-extrabold tracking-tight text-slate-900">
                  Chelsea Shirt Locker
                </h1>
                <span class="hidden sm:inline-flex items-center px-2 py-0.5 rounded-full text-[11px] font-semibold bg-chelsea-light text-chelsea-blue">
                  Checklist
                </span>
                <span id="storage-status-badge" class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-semibold bg-slate-100 text-slate-600" title="Browser storage status">
                  Checking storage...
                </span>
              </div>
              <p class="text-xs text-slate-500">Click any shirt card to toggle owned status</p>
            </div>
          </div>

          <!-- Global Collection Progress Pill -->
          <div class="flex items-center gap-3 bg-slate-50 border border-slate-200 rounded-xl px-3.5 py-2 min-w-[210px] sm:min-w-[250px]">
            <div class="flex-1">
              <div class="flex items-baseline justify-between text-xs mb-1">
                <span class="font-semibold text-slate-700">Collection</span>
                <span class="font-mono font-semibold text-chelsea-blue" id="global-progress-text">0 / 0 (0%)</span>
              </div>
              <div class="w-full h-2 bg-slate-200 rounded-full overflow-hidden">
                <div id="global-progress-bar" class="h-full bg-chelsea-blue rounded-full transition-all duration-300" style="width: 0%"></div>
              </div>
            </div>
          </div>
        </div>

        <!-- Right Controls: Silhouette Toggle, Add Shirt, Backup/Restore -->
        <div class="flex flex-wrap items-center gap-2">
          <!-- Sprite Locker Silhouette Toggle -->
          <button
            id="btn-silhouette-toggle"
            type="button"
            title="Dim uncollected shirts like locked sprites"
            class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg text-xs font-semibold border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition cursor-pointer"
          >
            <span id="silhouette-dot" class="w-2 h-2 rounded-full bg-chelsea-blue"></span>
            <span>Dim Missing: <strong id="silhouette-state-label">ON</strong></span>
          </button>

          <!-- Add New Shirt -->
          <button
            id="btn-open-add-modal"
            type="button"
            class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg text-xs font-semibold bg-chelsea-blue text-white hover:bg-chelsea-dark transition shadow-2xs cursor-pointer"
          >
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15" />
            </svg>
            <span>Add Shirt</span>
          </button>

          <!-- Export / Import Data -->
          <button
            id="btn-open-backup-modal"
            type="button"
            class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg text-xs font-semibold border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition cursor-pointer"
          >
            <svg class="w-3.5 h-3.5 text-slate-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5M16.5 12L12 16.5m0 0L7.5 12m4.5 4.5V3" />
            </svg>
            <span>Backup / JSON</span>
          </button>
        </div>
      </div>

      <!-- Second Row: Search + Status Pills + Type Filter Pills + Season Jump -->
      <div class="mt-3 pt-3 border-t border-slate-100 flex flex-col md:flex-row md:items-center gap-2.5">
        <!-- Search Input -->
        <div class="relative flex-shrink-0 w-full md:w-60">
          <svg class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 103.5 10.5a7.5 7.5 0 0013.15 6.15z" />
          </svg>
          <input
            id="search-input"
            type="text"
            placeholder="Search season, kit, sponsor..."
            class="w-full pl-9 pr-7 py-1.5 text-xs bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:bg-white focus:border-chelsea-blue transition"
          />
          <button
            id="btn-clear-search"
            type="button"
            class="hidden absolute right-2 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 text-xs font-bold px-1"
            aria-label="Clear search"
          >
            &times;
          </button>
        </div>

        <!-- Filter Pills Scroll Strip -->
        <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-0.5 flex-1">
          <!-- Ownership Status Segmented Pills -->
          <div id="status-filter-group" class="inline-flex items-center bg-slate-100 p-0.5 rounded-lg border border-slate-200/80 flex-shrink-0">
            <button data-status="all" class="status-pill px-2.5 py-1 rounded-md text-xs font-semibold bg-white text-slate-900 shadow-2xs transition cursor-pointer">All</button>
            <button data-status="owned" class="status-pill px-2.5 py-1 rounded-md text-xs font-semibold text-slate-600 hover:text-slate-900 transition cursor-pointer">Owned</button>
            <button data-status="missing" class="status-pill px-2.5 py-1 rounded-md text-xs font-semibold text-slate-600 hover:text-slate-900 transition cursor-pointer">Missing</button>
          </div>

          <span class="h-4 w-px bg-slate-200 flex-shrink-0"></span>

          <!-- Shirt Type Pills -->
          <div id="type-filter-group" class="inline-flex items-center gap-1.5 flex-shrink-0">
            <button data-type="All" class="type-pill px-2.5 py-1 rounded-full text-xs font-semibold bg-chelsea-blue text-white transition cursor-pointer">All Types</button>
            <button data-type="Home" class="type-pill px-2.5 py-1 rounded-full text-xs font-medium bg-white border border-slate-200 text-slate-600 hover:border-slate-300 transition cursor-pointer">Home</button>
            <button data-type="Away" class="type-pill px-2.5 py-1 rounded-full text-xs font-medium bg-white border border-slate-200 text-slate-600 hover:border-slate-300 transition cursor-pointer">Away</button>
            <button data-type="Third" class="type-pill px-2.5 py-1 rounded-full text-xs font-medium bg-white border border-slate-200 text-slate-600 hover:border-slate-300 transition cursor-pointer">Third</button>
            <button data-type="Goalkeeper" class="type-pill px-2.5 py-1 rounded-full text-xs font-medium bg-white border border-slate-200 text-slate-600 hover:border-slate-300 transition cursor-pointer">Goalkeeper</button>
            <button data-type="Training" class="type-pill px-2.5 py-1 rounded-full text-xs font-medium bg-white border border-slate-200 text-slate-600 hover:border-slate-300 transition cursor-pointer">Training</button>
            <button data-type="Special" class="type-pill px-2.5 py-1 rounded-full text-xs font-medium bg-white border border-slate-200 text-slate-600 hover:border-slate-300 transition cursor-pointer">Special</button>
          </div>
        </div>

        <!-- Quick Season Jump Dropdown -->
        <div class="flex-shrink-0">
          <select
            id="season-jump-select"
            aria-label="Jump to season"
            class="w-full md:w-auto text-xs font-medium bg-white border border-slate-200 rounded-lg px-2.5 py-1.5 text-slate-700 focus:outline-none focus:border-chelsea-blue cursor-pointer"
          >
            <option value="">Jump to season...</option>
          </select>
        </div>
      </div>
    </div>
  </header>

  <!-- =====================================================================
       MAIN CONTENT: Seasonal Checklist Sections
       ===================================================================== -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6">
    <!-- Informational Banner regarding Real Photos & Editable Data -->
    <div class="mb-6 bg-white border border-slate-200 rounded-xl p-3.5 sm:px-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
      <div class="flex items-start sm:items-center gap-2.5 text-xs text-slate-600">
        <span class="inline-flex items-center justify-center w-6 h-6 rounded-md bg-chelsea-light text-chelsea-blue font-bold flex-shrink-0">
          i
        </span>
        <p>
          <strong class="text-slate-800">Authentic Photos Only:</strong> No placeholder shirt graphics or guessed URLs are used. Drop or upload a real photo directly onto any <span class="font-mono text-[11px] bg-slate-100 px-1.5 py-0.5 rounded text-slate-700">Photo Needed</span> card, or paste a verified image URL. Entries flagged <span class="text-amber-700 font-semibold">Verify Entry</span> are secondary kits/training pieces for your confirmation.
        </p>
      </div>
      <div class="flex items-center gap-2 flex-shrink-0">
        <button id="btn-expand-all" type="button" class="text-xs font-semibold text-chelsea-blue hover:underline cursor-pointer">Expand All</button>
        <span class="text-slate-300">|</span>
        <button id="btn-collapse-all" type="button" class="text-xs font-semibold text-slate-500 hover:text-slate-800 hover:underline cursor-pointer">Collapse All</button>
      </div>
    </div>

    <!-- Container for Season Sections -->
    <div id="seasons-container" class="space-y-8"></div>

    <!-- Empty Filter State -->
    <div id="empty-state" class="hidden bg-white border border-slate-200 rounded-2xl p-12 text-center">
      <div class="w-12 h-12 rounded-full bg-slate-100 text-slate-400 flex items-center justify-center mx-auto mb-3">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 103.5 10.5a7.5 7.5 0 0013.15 6.15z" />
        </svg>
      </div>
      <h3 class="text-sm font-bold text-slate-900">No shirts match your current filters</h3>
      <p class="text-xs text-slate-500 mt-1">Try clearing your search query or switching back to "All" and "All Types".</p>
      <button id="btn-reset-filters" type="button" class="mt-4 px-4 py-2 rounded-lg text-xs font-semibold bg-chelsea-blue text-white hover:bg-chelsea-dark transition cursor-pointer">
        Reset All Filters
      </button>
    </div>
  </main>

  <!-- Hidden Shared File Input for Photo Uploads -->
  <input id="photo-file-input" type="file" accept="image/*" class="hidden" />

  <!-- =====================================================================
       MODAL 1: Photo URL / Edit Shirt Details Modal
       ===================================================================== -->
  <div id="edit-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white border border-slate-200 rounded-2xl max-w-md w-full shadow-xl overflow-hidden">
      <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
        <h2 id="edit-modal-title" class="text-sm font-bold text-slate-900">Edit Shirt & Photo</h2>
        <button type="button" class="close-modal text-slate-400 hover:text-slate-700 text-lg font-bold leading-none px-1 cursor-pointer">&times;</button>
      </div>
      <form id="edit-shirt-form" class="p-5 space-y-3.5 text-xs">
        <input type="hidden" id="form-shirt-id" />

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block font-semibold text-slate-700 mb-1">Season *</label>
            <input id="form-season" type="text" required placeholder="e.g. 2024–25" class="w-full px-3 py-2 border border-slate-200 rounded-lg focus:outline-none focus:border-chelsea-blue" />
          </div>
          <div>
            <label class="block font-semibold text-slate-700 mb-1">Kit Type *</label>
            <select id="form-type" class="w-full px-3 py-2 border border-slate-200 rounded-lg focus:outline-none focus:border-chelsea-blue bg-white">
              <option value="Home">Home</option>
              <option value="Away">Away</option>
              <option value="Third">Third</option>
              <option value="Goalkeeper">Goalkeeper</option>
              <option value="Training">Training</option>
              <option value="Special">Special</option>
            </select>
          </div>
        </div>

        <div>
          <label class="block font-semibold text-slate-700 mb-1">Shirt Name / Title *</label>
          <input id="form-name" type="text" required placeholder="e.g. 2024–25 Home Shirt" class="w-full px-3 py-2 border border-slate-200 rounded-lg focus:outline-none focus:border-chelsea-blue" />
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block font-semibold text-slate-700 mb-1">Manufacturer</label>
            <input id="form-manufacturer" type="text" placeholder="e.g. Nike, Adidas, Umbro" class="w-full px-3 py-2 border border-slate-200 rounded-lg focus:outline-none focus:border-chelsea-blue" />
          </div>
          <div>
            <label class="block font-semibold text-slate-700 mb-1">Front Sponsor</label>
            <input id="form-sponsor" type="text" placeholder="e.g. Samsung, Yokohama, None" class="w-full px-3 py-2 border border-slate-200 rounded-lg focus:outline-none focus:border-chelsea-blue" />
          </div>
        </div>

        <div>
          <label class="block font-semibold text-slate-700 mb-1">Real Photo URL (or upload file below)</label>
          <div class="flex gap-2">
            <input id="form-image-url" type="text" placeholder="https://... or upload local file" class="flex-1 px-3 py-2 border border-slate-200 rounded-lg focus:outline-none focus:border-chelsea-blue font-mono text-[11px]" />
            <button id="btn-modal-upload-file" type="button" class="px-3 py-2 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold whitespace-nowrap cursor-pointer">
              Upload File
            </button>
          </div>
          <div id="modal-image-preview-wrap" class="hidden mt-2 relative w-24 h-24 rounded-lg border border-slate-200 overflow-hidden bg-slate-50">
            <img id="modal-image-preview" src="" alt="Preview" class="w-full h-full object-contain" />
            <button id="btn-clear-modal-photo" type="button" title="Remove photo" class="absolute top-1 right-1 w-5 h-5 rounded-full bg-slate-900/75 text-white text-xs flex items-center justify-center hover:bg-red-600 cursor-pointer">&times;</button>
          </div>
        </div>

        <div>
          <label class="block font-semibold text-slate-700 mb-1">Notes / Edition Details</label>
          <input id="form-notes" type="text" placeholder="e.g. Munich 2012 Final, Match Issue, Long Sleeve..." class="w-full px-3 py-2 border border-slate-200 rounded-lg focus:outline-none focus:border-chelsea-blue" />
        </div>

        <div class="flex items-center justify-between pt-1">
          <label class="inline-flex items-center gap-2 cursor-pointer select-none">
            <input id="form-verified" type="checkbox" checked class="rounded border-slate-300 text-chelsea-blue focus:ring-chelsea-blue" />
            <span class="text-slate-700 font-medium">Entry details verified</span>
          </label>

          <button id="btn-delete-shirt" type="button" class="hidden text-red-600 hover:underline font-semibold cursor-pointer">
            Delete Entry
          </button>
        </div>

        <div class="pt-3 border-t border-slate-100 flex items-center justify-end gap-2">
          <button type="button" class="close-modal px-3.5 py-2 rounded-lg border border-slate-200 text-slate-600 font-semibold hover:bg-slate-50 cursor-pointer">Cancel</button>
          <button type="submit" class="px-4 py-2 rounded-lg bg-chelsea-blue text-white font-semibold hover:bg-chelsea-dark cursor-pointer">Save Shirt</button>
        </div>
      </form>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 2: Export / Import JSON & Reset Data Modal
       ===================================================================== -->
  <div id="backup-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white border border-slate-200 rounded-2xl max-w-lg w-full shadow-xl overflow-hidden">
      <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
        <h2 class="text-sm font-bold text-slate-900">Collection Backup & Data Management</h2>
        <button type="button" class="close-modal text-slate-400 hover:text-slate-700 text-lg font-bold leading-none px-1 cursor-pointer">&times;</button>
      </div>
      <div class="p-5 space-y-4 text-xs text-slate-600">
        <p>
          Your ownership checklist, added shirts, and uploaded photos are saved automatically in your browser's <code class="font-mono bg-slate-100 px-1 py-0.5 rounded">localStorage</code>. Export a JSON backup anytime to transfer devices or edit the raw dataset directly.
        </p>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
          <button id="btn-export-json" type="button" class="flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-chelsea-blue text-white font-semibold hover:bg-chelsea-dark transition cursor-pointer">
            <span>Download JSON Backup</span>
          </button>
          <label class="flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl border border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-800 font-semibold transition cursor-pointer">
            <span>Import JSON File</span>
            <input id="import-json-input" type="file" accept="application/json" class="hidden" />
          </label>
        </div>

        <div class="pt-3 border-t border-slate-100 flex items-center justify-between">
          <span class="text-slate-500">Restore original seeded catalog?</span>
          <button id="btn-reset-default-data" type="button" class="px-3 py-1.5 rounded-lg border border-red-200 text-red-600 hover:bg-red-50 font-semibold cursor-pointer">
            Reset to Default Seed
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Toast Notification Banner -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 pointer-events-none opacity-0 translate-y-2 transition-all duration-200 bg-slate-900 text-white text-xs font-medium px-4 py-2.5 rounded-xl shadow-lg">
    Saved
  </div>

  <!-- =====================================================================
       APPLICATION LOGIC & EDITABLE SEED DATASET
       ===================================================================== -->
  <script>
    /**
     * =========================================================================
     * EDITABLE SEED DATASET: CHELSEA FC SHIRTS BY SEASON
     * =========================================================================
     * - You can edit this array directly in the file, or add/edit via the UI.
     * - `image`: Leave as "" until you supply a real photo URL or upload one
     *   through the UI. Never uses guessed URLs or synthetic illustrations.
     * - `verified`: `true` for high-confidence primary releases; `false` for
     *   secondary/training/GK items flagged for your personal confirmation.
     */
    const DEFAULT_SHIRT_DATA = [
      // ==================== 2024–25 SEASON ====================
      {
        id: '2024-25-home',
        season: '2024–25',
        name: '2024–25 Home Shirt',
        type: 'Home',
        manufacturer: 'Nike',
        sponsor: 'None (Launch) / DAMAC (Late Season)',
        verified: true,
        notes: 'Blue flame melting-pot graphic pattern with orange/white trim',
        image: ''
      },
      {
        id: '2024-25-away',
        season: '2024–25',
        name: '2024–25 Away Shirt',
        type: 'Away',
        manufacturer: 'Nike',
        sponsor: 'None (Launch) / DAMAC (Late Season)',
        verified: true,
        notes: 'Guava Ice / off-white base with Team Orange and Rush Blue accents',
        image: ''
      },
      {
        id: '2024-25-third',
        season: '2024–25',
        name: '2024–25 Third Shirt',
        type: 'Third',
        manufacturer: 'Nike',
        sponsor: 'None (Launch)',
        verified: true,
        notes: 'Black/Anthracite punk-inspired design with vertical Swoosh & pink/yellow trim',
        image: ''
      },
      {
        id: '2024-25-gk-yellow',
        season: '2024–25',
        name: '2024–25 Goalkeeper Home Shirt (Yellow)',
        type: 'Goalkeeper',
        manufacturer: 'Nike',
        sponsor: 'None (Launch)',
        verified: false,
        notes: 'Nike Gardien V template in Opti Yellow — verify exact retail colorway',
        image: ''
      },
      {
        id: '2024-25-training',
        season: '2024–25',
        name: '2024–25 Strike Training Top',
        type: 'Training',
        manufacturer: 'Nike',
        sponsor: 'BingX',
        verified: false,
        notes: 'Obsidian navy / royal blue training jersey with BingX sleeve/front branding',
        image: ''
      },
      {
        id: '2024-25-uecl-final',
        season: '2024–25',
        name: '2025 UEFA Conference League Final Edition',
        type: 'Special',
        manufacturer: 'Nike',
        sponsor: 'DAMAC',
        verified: true,
        notes: 'Wrocław Final match-detail shirt (vs Real Betis, May 2025)',
        image: ''
      },

      // ==================== 2023–24 SEASON ====================
      {
        id: '2023-24-home',
        season: '2023–24',
        name: '2023–24 Home Shirt',
        type: 'Home',
        manufacturer: 'Nike',
        sponsor: 'None (Launch) / Infinite Athlete',
        verified: true,
        notes: '1997–98 tribute design with white underarm panels and iridescent crest',
        image: ''
      },
      {
        id: '2023-24-away',
        season: '2023–24',
        name: '2023–24 Away Shirt',
        type: 'Away',
        manufacturer: 'Nike',
        sponsor: 'None (Launch) / Infinite Athlete',
        verified: true,
        notes: 'Soar blue / navy geometric diamond knit inspired by 2002–03 away',
        image: ''
      },
      {
        id: '2023-24-third',
        season: '2023–24',
        name: '2023–24 Third Shirt',
        type: 'Third',
        manufacturer: 'Nike',
        sponsor: 'None (Launch) / Infinite Athlete',
        verified: true,
        notes: 'Mint Foam / Eton Blue inspired by 1986–87 Jade away kit',
        image: ''
      },
      {
        id: '2023-24-gk',
        season: '2023–24',
        name: '2023–24 Goalkeeper Shirt (Black/Anthracite)',
        type: 'Goalkeeper',
        manufacturer: 'Nike',
        sponsor: 'Infinite Athlete',
        verified: false,
        notes: 'Nike Gardien IV template — verify primary vs alternate GK colorway',
        image: ''
      },
      {
        id: '2023-24-training',
        season: '2023–24',
        name: '2023–24 Strike Training Top',
        type: 'Training',
        manufacturer: 'Nike',
        sponsor: 'Trivago',
        verified: true,
        notes: 'White / Rush Blue training top with Trivago front sponsor',
        image: ''
      },

      // ==================== 2022–23 SEASON ====================
      {
        id: '2022-23-home',
        season: '2022–23',
        name: '2022–23 Home Shirt',
        type: 'Home',
        manufacturer: 'Nike',
        sponsor: 'Three (3)',
        verified: true,
        notes: 'Henley button collar with turquoise/white lion pattern trim (Ted Drake tribute)',
        image: ''
      },
      {
        id: '2022-23-away',
        season: '2022–23',
        name: '2022–23 Away Shirt',
        type: 'Away',
        manufacturer: 'Nike',
        sponsor: 'Three (3)',
        verified: true,
        notes: 'White with turquoise horizontal lion-themed hoops',
        image: ''
      },
      {
        id: '2022-23-third',
        season: '2022–23',
        name: '2022–23 Third Shirt',
        type: 'Third',
        manufacturer: 'Nike',
        sponsor: 'Three (3)',
        verified: true,
        notes: 'Sesame gold / black with orange accents',
        image: ''
      },
      {
        id: '2022-23-gk',
        season: '2022–23',
        name: '2022–23 Goalkeeper Shirt (Green)',
        type: 'Goalkeeper',
        manufacturer: 'Nike',
        sponsor: 'Three (3)',
        verified: false,
        notes: 'Spark Green Nike Gardien IV goalkeeper jersey',
        image: ''
      },
      {
        id: '2022-23-training',
        season: '2022–23',
        name: '2022–23 Training Jersey',
        type: 'Training',
        manufacturer: 'Nike',
        sponsor: 'Trivago',
        verified: true,
        notes: 'Navy / turquoise training shirt with Trivago sponsor',
        image: ''
      },

      // ==================== 2021–22 SEASON ====================
      {
        id: '2021-22-home',
        season: '2021–22',
        name: '2021–22 Home Shirt',
        type: 'Home',
        manufacturer: 'Nike',
        sponsor: 'Three (3)',
        verified: true,
        notes: 'Op-art zigzag/checkered blue graphic with yellow side stripes & Swoosh',
        image: ''
      },
      {
        id: '2021-22-away',
        season: '2021–22',
        name: '2021–22 Away Shirt',
        type: 'Away',
        manufacturer: 'Nike',
        sponsor: 'Three (3)',
        verified: true,
        notes: 'Opti Yellow with black pinstripes and black collar/cuffs',
        image: ''
      },
      {
        id: '2021-22-third',
        season: '2021–22',
        name: '2021–22 Third Shirt',
        type: 'Third',
        manufacturer: 'Nike',
        sponsor: 'Three (3)',
        verified: true,
        notes: 'Blustery green / black ACG-inspired geometric pattern with crimson trim',
        image: ''
      },
      {
        id: '2021-22-cwc',
        season: '2021–22',
        name: '2021–22 FIFA Club World Cup Champions Shirt',
        type: 'Special',
        manufacturer: 'Nike',
        sponsor: 'Three (3)',
        verified: true,
        notes: 'Home shirt featuring gold FIFA World Champions 2021 badge in center chest',
        image: ''
      },
      {
        id: '2021-22-gk',
        season: '2021–22',
        name: '2021–22 Goalkeeper Shirt (Orange)',
        type: 'Goalkeeper',
        manufacturer: 'Nike',
        sponsor: 'Three (3)',
        verified: false,
        notes: 'Crimson/Orange Nike goalkeeper kit worn by Édouard Mendy',
        image: ''
      },

      // ==================== 2020–21 SEASON ====================
      {
        id: '2020-21-home',
        season: '2020–21',
        name: '2020–21 Home Shirt',
        type: 'Home',
        manufacturer: 'Nike',
        sponsor: 'Three (3)',
        verified: true,
        notes: 'Savile Row tailoring-inspired herringbone knit; first Three (3) sponsor kit',
        image: ''
      },
      {
        id: '2020-21-away',
        season: '2020–21',
        name: '2020–21 Away Shirt',
        type: 'Away',
        manufacturer: 'Nike',
        sponsor: 'Three (3)',
        verified: true,
        notes: 'Arctic Blue herringbone pattern with dark navy trim',
        image: ''
      },
      {
        id: '2020-21-third',
        season: '2020–21',
        name: '2020–21 Third Shirt',
        type: 'Third',
        manufacturer: 'Nike',
        sponsor: 'Three (3)',
        verified: true,
        notes: 'Ember Glow / Ultramarine Air Max 180-inspired faded vertical stripes',
        image: ''
      },
      {
        id: '2020-21-ucl-final',
        season: '2020–21',
        name: '2021 UEFA Champions League Final Porto Edition',
        type: 'Special',
        manufacturer: 'Nike',
        sponsor: 'Three (3)',
        verified: true,
        notes: '29 May 2021 Porto Final match-detail shirt (Manchester City 0–1 Chelsea)',
        image: ''
      },
      {
        id: '2020-21-gk',
        season: '2020–21',
        name: '2020–21 Goalkeeper Shirt (Volt Green)',
        type: 'Goalkeeper',
        manufacturer: 'Nike',
        sponsor: 'Three (3)',
        verified: false,
        notes: 'Bright green Nike Gardien III template worn in Porto Final',
        image: ''
      },

      // ==================== 2019–20 SEASON ====================
      {
        id: '2019-20-home',
        season: '2019–20',
        name: '2019–20 Home Shirt',
        type: 'Home',
        manufacturer: 'Nike',
        sponsor: 'Yokohama Tyres',
        verified: true,
        notes: 'Stamford Bridge architecture-inspired all-over graphic pattern',
        image: ''
      },
      {
        id: '2019-20-away',
        season: '2019–20',
        name: '2019–20 Away Shirt',
        type: 'Away',
        manufacturer: 'Nike',
        sponsor: 'Yokohama Tyres',
        verified: true,
        notes: 'White polo collar shirt with red & blue cuff/collar trim (Mod culture tribute)',
        image: ''
      },
      {
        id: '2019-20-third',
        season: '2019–20',
        name: '2019–20 Third Shirt',
        type: 'Third',
        manufacturer: 'Nike',
        sponsor: 'Yokohama Tyres',
        verified: true,
        notes: 'Black/orange 90s Nike Futura throwback shirt',
        image: ''
      },
      {
        id: '2019-20-fa-cup-1970',
        season: '2019–20',
        name: '1970 FA Cup 50th Anniversary Commemorative Shirt',
        type: 'Special',
        manufacturer: 'Nike',
        sponsor: 'Yokohama (Tonal Blue)',
        verified: true,
        notes: 'Limited edition royal blue shirt with yellow trim & vintage 1970 FA Cup crest',
        image: ''
      },

      // ==================== 2016–17 SEASON ====================
      {
        id: '2016-17-home',
        season: '2016–17',
        name: '2016–17 Home Shirt (Premier League Champions)',
        type: 'Home',
        manufacturer: 'Adidas',
        sponsor: 'Yokohama Tyres',
        verified: true,
        notes: 'Final Adidas home kit; tonal embossed lions and white V-neck collar',
        image: ''
      },
      {
        id: '2016-17-away',
        season: '2016–17',
        name: '2016–17 Away Shirt',
        type: 'Away',
        manufacturer: 'Adidas',
        sponsor: 'Yokohama Tyres',
        verified: true,
        notes: 'Black & grey melange horizontal stripes with neon yellow accents',
        image: ''
      },
      {
        id: '2016-17-third',
        season: '2016–17',
        name: '2016–17 Third Shirt',
        type: 'Third',
        manufacturer: 'Adidas',
        sponsor: 'Yokohama Tyres',
        verified: true,
        notes: 'White with royal blue shoulders/three stripes and embossed lion sleeves',
        image: ''
      },

      // ==================== 2015–16 SEASON ====================
      {
        id: '2015-16-home',
        season: '2015–16',
        name: '2015–16 Home Shirt',
        type: 'Home',
        manufacturer: 'Adidas',
        sponsor: 'Yokohama Tyres',
        verified: true,
        notes: 'First Yokohama Tyres season; royal blue with subtle tonal pinstripes & buttoned Henley collar',
        image: ''
      },
      {
        id: '2015-16-away',
        season: '2015–16',
        name: '2015–16 Away Shirt',
        type: 'Away',
        manufacturer: 'Adidas',
        sponsor: 'Yokohama Tyres',
        verified: true,
        notes: 'White with red & royal blue sleeve cuff trim and royal blue Adidas 3-stripes',
        image: ''
      },
      {
        id: '2015-16-third',
        season: '2015–16',
        name: '2015–16 Third Shirt',
        type: 'Third',
        manufacturer: 'Adidas',
        sponsor: 'Yokohama Tyres',
        verified: true,
        notes: 'Black with white horizontal stripes and subtle fingerprint texture',
        image: ''
      },
      {
        id: '2015-16-gk-home',
        season: '2015–16',
        name: '2015–16 Goalkeeper Home Shirt (Green)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Yokohama Tyres',
        verified: true,
        notes: 'Two-tone Green / Dark Green Adidas goalkeeper kit',
        image: ''
      },
      {
        id: '2015-16-gk-away',
        season: '2015–16',
        name: '2015–16 Goalkeeper Away Shirt (Red / Coral)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Yokohama Tyres',
        verified: false,
        notes: 'Red / Coral alternate Adidas goalkeeper kit — verify retail release vs match issue',
        image: ''
      },
      {
        id: '2015-16-training',
        season: '2015–16',
        name: '2015–16 Training Shirt',
        type: 'Training',
        manufacturer: 'Adidas',
        sponsor: 'Yokohama Tyres',
        verified: false,
        notes: 'Adidas Condivo/training jersey with Yokohama Tyres sponsor — verify primary colorway',
        image: ''
      },

      // ==================== 2014–15 SEASON ====================
      {
        id: '2014-15-home',
        season: '2014–15',
        name: '2014–15 Home Shirt (Premier League Champions)',
        type: 'Home',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Premier League & League Cup winners; royal blue with tonal two-tone horizontal front hoops',
        image: ''
      },
      {
        id: '2014-15-away',
        season: '2014–15',
        name: '2014–15 Away Shirt',
        type: 'Away',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Yellow with royal blue polo collar & shoulder 3-stripes',
        image: ''
      },
      {
        id: '2014-15-third',
        season: '2014–15',
        name: '2014–15 Third Shirt',
        type: 'Third',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Dark navy with turquoise soundwave graphic across chest',
        image: ''
      },
      {
        id: '2014-15-gk-home',
        season: '2014–15',
        name: '2014–15 Goalkeeper Home Shirt (Orange / Green)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Adidas 2014–15 goalkeeper template worn by Thibaut Courtois & Petr Čech',
        image: ''
      },
      {
        id: '2014-15-gk-away',
        season: '2014–15',
        name: '2014–15 Goalkeeper Away Shirt (Light Blue / Purple)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: false,
        notes: 'Alternate Adidas goalkeeper colorway — verify exact retail variant',
        image: ''
      },
      {
        id: '2014-15-training',
        season: '2014–15',
        name: '2014–15 Training Shirt',
        type: 'Training',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: false,
        notes: 'Adidas training top with Samsung front sponsor — verify primary colorway',
        image: ''
      },
      {
        id: '2014-15-foundation-special',
        season: '2014–15',
        name: '2014–15 Chelsea FC Foundation Special Edition',
        type: 'Special',
        manufacturer: 'Adidas',
        sponsor: 'Chelsea FC Foundation',
        verified: true,
        notes: 'One-off match edition featuring Chelsea FC Foundation logo in place of Samsung',
        image: ''
      },

      // ==================== 2013–14 SEASON ====================
      {
        id: '2013-14-home',
        season: '2013–14',
        name: '2013–14 Home Shirt',
        type: 'Home',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Royal blue with tonal embossed vertical stripes & white V-neck collar',
        image: ''
      },
      {
        id: '2013-14-away',
        season: '2013–14',
        name: '2013–14 Away Shirt',
        type: 'Away',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'White with red & royal blue horizontal chest bands',
        image: ''
      },
      {
        id: '2013-14-third',
        season: '2013–14',
        name: '2013–14 Third Shirt',
        type: 'Third',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Black with metallic silver trim & Adidas 3-stripes',
        image: ''
      },
      {
        id: '2013-14-gk-home',
        season: '2013–14',
        name: '2013–14 Goalkeeper Home Shirt (Gold / Green)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Adidas 2013–14 primary goalkeeper kit worn by Petr Čech',
        image: ''
      },
      {
        id: '2013-14-gk-away',
        season: '2013–14',
        name: '2013–14 Goalkeeper Away Shirt (Purple / Pink)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: false,
        notes: 'Alternate Adidas goalkeeper colorway — verify retail release',
        image: ''
      },
      {
        id: '2013-14-training',
        season: '2013–14',
        name: '2013–14 Training Shirt',
        type: 'Training',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: false,
        notes: 'Adidas training shirt with Samsung front sponsor — verify primary colorway',
        image: ''
      },

      // ==================== 2012–13 SEASON ====================
      {
        id: '2012-13-home',
        season: '2012–13',
        name: '2012–13 Home Shirt (Europa League Winners)',
        type: 'Home',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Royal blue with metallic gold Adidas 3-stripes, crest & Samsung branding',
        image: ''
      },
      {
        id: '2012-13-away',
        season: '2012–13',
        name: '2012–13 Away Shirt',
        type: 'Away',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'White with sky blue diagonal chest sash and navy trim',
        image: ''
      },
      {
        id: '2012-13-third',
        season: '2012–13',
        name: '2012–13 Third Shirt',
        type: 'Third',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Black with yellow Adidas stripes & subtle geometric chest graphic',
        image: ''
      },
      {
        id: '2012-13-gk-home',
        season: '2012–13',
        name: '2012–13 Goalkeeper Home Shirt (Green)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Green / Dark Green Adidas goalkeeper shirt worn in Amsterdam Final',
        image: ''
      },
      {
        id: '2012-13-gk-away',
        season: '2012–13',
        name: '2012–13 Goalkeeper Away/Third Shirt (Purple / Grey)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: false,
        notes: 'Alternate Adidas goalkeeper colorway — verify retail release',
        image: ''
      },
      {
        id: '2012-13-training',
        season: '2012–13',
        name: '2012–13 Training Shirt',
        type: 'Training',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: false,
        notes: 'Adidas training shirt with Samsung front sponsor — verify primary colorway',
        image: ''
      },
      {
        id: '2012-13-amsterdam-final',
        season: '2012–13',
        name: '2013 UEFA Europa League Final Amsterdam Edition',
        type: 'Special',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: '15 May 2013 Amsterdam Final match detail shirt (Benfica 1–2 Chelsea)',
        image: ''
      },

      // ==================== 2011–12 SEASON ====================
      {
        id: '2011-12-home',
        season: '2011–12',
        name: '2011–12 Home Shirt',
        type: 'Home',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Shadow horizontal stripes on chest with white shoulder three-stripes',
        image: ''
      },
      {
        id: '2011-12-away',
        season: '2011–12',
        name: '2011–12 Away Shirt',
        type: 'Away',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Black with cyan/aqua gradient grid blocks across upper chest',
        image: ''
      },
      {
        id: '2011-12-third',
        season: '2011–12',
        name: '2011–12 Third Shirt',
        type: 'Third',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'White with navy asymmetrical chest sash and yellow trim',
        image: ''
      },
      {
        id: '2011-12-munich-final',
        season: '2011–12',
        name: '2012 UEFA Champions League Final Munich Edition',
        type: 'Special',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: '19 May 2012 Munich Final gold-lettered match detail shirt (Bayern Munich 1–1 Chelsea, 3–4 pens)',
        image: ''
      },
      {
        id: '2011-12-gk-green',
        season: '2011–12',
        name: '2011–12 Goalkeeper Shirt (Petr Čech Green)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: false,
        notes: 'Green Adidas goalkeeper jersey worn by Petr Čech in the 2012 UCL Final',
        image: ''
      },

      // ==================== 2010–11 SEASON ====================
      {
        id: '2010-11-home',
        season: '2010–11',
        name: '2010–11 Home Shirt',
        type: 'Home',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Royal blue with red collar trim & white Adidas 3-stripes',
        image: ''
      },
      {
        id: '2010-11-away',
        season: '2010–11',
        name: '2010–11 Away Shirt',
        type: 'Away',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Black with orange/amber shoulder stripes & pixelated horizontal fade',
        image: ''
      },
      {
        id: '2010-11-third',
        season: '2010–11',
        name: '2010–11 Third Shirt',
        type: 'Third',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Teal/Green with central royal blue & navy vertical stripes',
        image: ''
      },
      {
        id: '2010-11-gk-home',
        season: '2010–11',
        name: '2010–11 Goalkeeper Home Shirt (Metallic Silver / Grey)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Metallic Silver / Grey Adidas goalkeeper shirt with black trim',
        image: ''
      },
      {
        id: '2010-11-gk-away',
        season: '2010–11',
        name: '2010–11 Goalkeeper Away Shirt (Yellow / Green)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: false,
        notes: 'Alternate Yellow / Green Adidas goalkeeper kit — verify exact retail colorway',
        image: ''
      },
      {
        id: '2010-11-training',
        season: '2010–11',
        name: '2010–11 Training Shirt',
        type: 'Training',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: false,
        notes: 'Adidas training shirt with Samsung front sponsor — verify primary colorway',
        image: ''
      },

      // ==================== 2009–10 SEASON ====================
      {
        id: '2009-10-home',
        season: '2009–10',
        name: '2009–10 Home Shirt (Double Winners)',
        type: 'Home',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Premier League & FA Cup Double winners; royal blue with zipped polo collar & anatomical seams',
        image: ''
      },
      {
        id: '2009-10-away',
        season: '2009–10',
        name: '2009–10 Away Shirt',
        type: 'Away',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Dark navy with fluorescent yellow horizontal chest stripes',
        image: ''
      },
      {
        id: '2009-10-third',
        season: '2009–10',
        name: '2009–10 Third Shirt',
        type: 'Third',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'White with navy & royal blue vertical/diagonal chest accent',
        image: ''
      },
      {
        id: '2009-10-gk-home',
        season: '2009–10',
        name: '2009–10 Goalkeeper Home Shirt (Vibrant Lime / Neon Green)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Vibrant Lime / Neon Green Adidas goalkeeper kit worn by Petr Čech',
        image: ''
      },
      {
        id: '2009-10-gk-away',
        season: '2009–10',
        name: '2009–10 Goalkeeper Away Shirt (Burgundy / Grey)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: false,
        notes: 'Alternate Burgundy / Maroon or Grey Adidas GK shirt — verify exact retail variant',
        image: ''
      },
      {
        id: '2009-10-training',
        season: '2009–10',
        name: '2009–10 Training Shirt',
        type: 'Training',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: false,
        notes: 'Adidas training jersey with Samsung front sponsor — verify primary colorway',
        image: ''
      },
      {
        id: '2009-10-fa-cup-final',
        season: '2009–10',
        name: '2010 FA Cup Final Wembley Edition',
        type: 'Special',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: '15 May 2010 Wembley Final match detail shirt (Chelsea 1–0 Portsmouth)',
        image: ''
      },

      // ==================== 2008–09 SEASON ====================
      {
        id: '2008-09-home',
        season: '2008–09',
        name: '2008–09 Home Shirt (FA Cup Winners)',
        type: 'Home',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Royal blue with white polo collar & gold piping; first season with shortened Samsung logo',
        image: ''
      },
      {
        id: '2008-09-away',
        season: '2008–09',
        name: '2008–09 Away Shirt',
        type: 'Away',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Black with white & royal blue trim',
        image: ''
      },
      {
        id: '2008-09-third',
        season: '2008–09',
        name: '2008–09 Third Shirt',
        type: 'Third',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Yellow with navy trim and collar',
        image: ''
      },
      {
        id: '2008-09-gk-home',
        season: '2008–09',
        name: '2008–09 Goalkeeper Home Shirt (Orange / Neon Yellow)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: 'Orange / Neon Yellow Adidas goalkeeper shirt worn by Petr Čech',
        image: ''
      },
      {
        id: '2008-09-gk-away',
        season: '2008–09',
        name: '2008–09 Goalkeeper Away/Third Shirt (Light Blue / Grey)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: false,
        notes: 'Alternate Light Blue / Grey Adidas GK shirt — verify exact retail colorway',
        image: ''
      },
      {
        id: '2008-09-training',
        season: '2008–09',
        name: '2008–09 Training Shirt',
        type: 'Training',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: false,
        notes: 'Adidas training jersey with Samsung front sponsor — verify primary colorway',
        image: ''
      },
      {
        id: '2008-09-fa-cup-final',
        season: '2008–09',
        name: '2009 FA Cup Final Wembley Edition',
        type: 'Special',
        manufacturer: 'Adidas',
        sponsor: 'Samsung',
        verified: true,
        notes: '30 May 2009 Wembley Final match detail shirt (Chelsea 2–1 Everton)',
        image: ''
      },

      // ==================== 2007–08 SEASON ====================
      {
        id: '2007-08-home',
        season: '2007–08',
        name: '2007–08 Home Shirt',
        type: 'Home',
        manufacturer: 'Adidas',
        sponsor: 'Samsung Mobile',
        verified: true,
        notes: '2006–08 Royal Blue Home carryover worn with 2007–08 Premier League / UCL badges',
        image: ''
      },
      {
        id: '2007-08-away',
        season: '2007–08',
        name: '2007–08 Away Shirt',
        type: 'Away',
        manufacturer: 'Adidas',
        sponsor: 'Samsung Mobile',
        verified: true,
        notes: 'Fluorescent Volt Yellow with black trim & Adidas 3-stripes',
        image: ''
      },
      {
        id: '2007-08-third',
        season: '2007–08',
        name: '2007–08 Third Shirt',
        type: 'Third',
        manufacturer: 'Adidas',
        sponsor: 'Samsung Mobile',
        verified: true,
        notes: 'White with royal blue & black trim (2006–07 away carried over as 3rd kit)',
        image: ''
      },
      {
        id: '2007-08-gk-home',
        season: '2007–08',
        name: '2007–08 Goalkeeper Home Shirt (Green / Orange)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung Mobile',
        verified: true,
        notes: 'Adidas 2007–08 goalkeeper jersey worn by Petr Čech',
        image: ''
      },
      {
        id: '2007-08-gk-third',
        season: '2007–08',
        name: '2007–08 Goalkeeper Third Shirt (Dark Grey / Black)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung Mobile',
        verified: false,
        notes: 'Dark Grey / Black Adidas GK shirt — verify exact retail colorway',
        image: ''
      },
      {
        id: '2007-08-training',
        season: '2007–08',
        name: '2007–08 Training Shirt',
        type: 'Training',
        manufacturer: 'Adidas',
        sponsor: 'Samsung Mobile',
        verified: false,
        notes: 'Adidas training shirt with Samsung Mobile sponsor — verify primary colorway',
        image: ''
      },
      {
        id: '2007-08-moscow-final',
        season: '2007–08',
        name: '2008 UEFA Champions League Final Moscow Edition',
        type: 'Special',
        manufacturer: 'Adidas',
        sponsor: 'Samsung Mobile',
        verified: true,
        notes: '21 May 2008 Luzhniki Stadium Moscow Final match detail shirt (Man Utd 1–1 Chelsea)',
        image: ''
      },

      // ==================== 2006–07 SEASON ====================
      {
        id: '2006-07-home',
        season: '2006–07',
        name: '2006–07 Home Shirt (First Adidas Kit)',
        type: 'Home',
        manufacturer: 'Adidas',
        sponsor: 'Samsung Mobile',
        verified: true,
        notes: 'First Adidas Chelsea home shirt; royal blue with white shoulder 3-stripes (worn 2006–08)',
        image: ''
      },
      {
        id: '2006-07-away',
        season: '2006–07',
        name: '2006–07 Away Shirt',
        type: 'Away',
        manufacturer: 'Adidas',
        sponsor: 'Samsung Mobile',
        verified: true,
        notes: 'White with royal blue & navy trim',
        image: ''
      },
      {
        id: '2006-07-third',
        season: '2006–07',
        name: '2006–07 Third Shirt',
        type: 'Third',
        manufacturer: 'Adidas',
        sponsor: 'Samsung Mobile',
        verified: true,
        notes: 'Black with white trim & Adidas 3-stripes',
        image: ''
      },
      {
        id: '2006-07-gk-home',
        season: '2006–07',
        name: '2006–07 Goalkeeper Home Shirt (Orange / Amber)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung Mobile',
        verified: true,
        notes: 'Orange / Amber Adidas goalkeeper shirt',
        image: ''
      },
      {
        id: '2006-07-gk-away',
        season: '2006–07',
        name: '2006–07 Goalkeeper Away/Third Shirt (Green / Grey)',
        type: 'Goalkeeper',
        manufacturer: 'Adidas',
        sponsor: 'Samsung Mobile',
        verified: false,
        notes: 'Green / Grey Adidas GK shirt — verify exact retail colorway',
        image: ''
      },
      {
        id: '2006-07-ucl-training',
        season: '2006–07',
        name: '2006–07 UEFA Champions League Training Shirt',
        type: 'Training',
        manufacturer: 'Adidas',
        sponsor: 'Samsung Mobile',
        verified: false,
        notes: 'Adidas UCL training jersey with Samsung Mobile sponsor — verify colorway',
        image: ''
      },
      {
        id: '2006-07-fa-cup-final',
        season: '2006–07',
        name: '2007 FA Cup Final Wembley Edition',
        type: 'Special',
        manufacturer: 'Adidas',
        sponsor: 'Samsung Mobile',
        verified: true,
        notes: '19 May 2007 New Wembley Final match detail shirt (Chelsea 1–0 Man Utd)',
        image: ''
      },

      // ==================== 2005–06 SEASON ====================
      {
        id: '2005-06-home',
        season: '2005–06',
        name: '2005–06 Centenary Home Shirt (Back-to-Back Champions)',
        type: 'Home',
        manufacturer: 'Umbro',
        sponsor: 'Samsung Mobile',
        verified: true,
        notes: 'Royal blue with gold Centenary crest & trim; final Umbro & first Samsung Mobile shirt',
        image: ''
      },
      {
        id: '2005-06-away',
        season: '2005–06',
        name: '2005–06 Away Shirt',
        type: 'Away',
        manufacturer: 'Umbro',
        sponsor: 'Samsung Mobile',
        verified: true,
        notes: 'Sky Blue / Light Blue with navy trim and Umbro Centenary crest',
        image: ''
      },
      {
        id: '2005-06-third',
        season: '2005–06',
        name: '2005–06 Third Shirt (Black / Navy)',
        type: 'Third',
        manufacturer: 'Umbro',
        sponsor: 'Samsung Mobile / Fly Emirates',
        verified: false,
        notes: 'Black / Navy carryover or European third kit — verify Samsung Mobile vs Emirates retail release',
        image: ''
      },
      {
        id: '2005-06-gk-centenary',
        season: '2005–06',
        name: '2005–06 Centenary Goalkeeper Shirt (Green / Grey)',
        type: 'Goalkeeper',
        manufacturer: 'Umbro',
        sponsor: 'Samsung Mobile',
        verified: true,
        notes: 'Green / Grey Umbro Centenary goalkeeper kit with gold crest',
        image: ''
      },
      {
        id: '2005-06-training',
        season: '2005–06',
        name: '2005–06 Centenary Training Jersey',
        type: 'Training',
        manufacturer: 'Umbro',
        sponsor: 'Samsung Mobile',
        verified: false,
        notes: 'Umbro Centenary training top — verify exact retail colorway',
        image: ''
      },

      // ==================== 2004–05 SEASON ====================
      {
        id: '2004-05-home',
        season: '2004–05',
        name: '2004–05 Home Shirt (50-Year Title Winners)',
        type: 'Home',
        manufacturer: 'Umbro',
        sponsor: 'Fly Emirates',
        verified: true,
        notes: 'Iconic Mourinho debut Premier League title shirt with white shoulder panels',
        image: ''
      },
      {
        id: '2004-05-away',
        season: '2004–05',
        name: '2004–05 Away Shirt',
        type: 'Away',
        manufacturer: 'Umbro',
        sponsor: 'Fly Emirates',
        verified: true,
        notes: 'Black with silver/grey central vertical stripe',
        image: ''
      },
      {
        id: '2004-05-third',
        season: '2004–05',
        name: '2004–05 Third Shirt',
        type: 'Third',
        manufacturer: 'Umbro',
        sponsor: 'Fly Emirates',
        verified: true,
        notes: 'White with royal blue shoulders & twin horizontal chest bands',
        image: ''
      },
      {
        id: '2004-05-centenary',
        season: '2004–05',
        name: '1905–2005 Centenary Special Edition Shirt',
        type: 'Special',
        manufacturer: 'Umbro',
        sponsor: 'Fly Emirates',
        verified: true,
        notes: 'Gold-trimmed Centenary crest commemorative edition',
        image: ''
      },

      // ==================== 1997–98 SEASON ====================
      {
        id: '1997-98-home',
        season: '1997–98',
        name: '1997–98 Home Shirt (Cup Winners’ Cup)',
        type: 'Home',
        manufacturer: 'Umbro',
        sponsor: 'Autoglass',
        verified: true,
        notes: 'Classic Umbro collar with Autoglass sponsor & white side/underarm panels',
        image: ''
      },
      {
        id: '1997-98-away',
        season: '1997–98',
        name: '1997–98 Away Shirt',
        type: 'Away',
        manufacturer: 'Umbro',
        sponsor: 'Autoglass',
        verified: true,
        notes: 'Yellow with royal blue chest/shoulder paneling',
        image: ''
      }
    ];

    // =========================================================================
    // STORAGE KEYS & APPLICATION STATE
    // =========================================================================
    const STORAGE_KEYS = {
      SHIRTS: 'chelsea_shirt_locker_catalog_v1',
      OWNED: 'chelsea_shirt_locker_owned_v1',
      PREFS: 'chelsea_shirt_locker_prefs_v1',
      PHOTOS_FALLBACK: 'chelsea_shirt_locker_photos_v1',
      CACHE_NAME: 'chelsea_shirt_locker_cache_v1',
      IDB_NAME: 'chelsea_shirt_locker_media_db',
      IDB_STORE: 'shirt_photos'
    };

    const state = {
      shirts: [],
      photosMap: new Map(), // In-memory cache of shirtId -> image URL/DataURL
      ownedIds: new Set(),
      silhouetteMode: true,
      collapsedSeasons: new Set(),
      activeUploadTargetId: null,
      storageMode: 'checking',
      filters: {
        search: '',
        status: 'all',
        type: 'All'
      }
    };

    // =========================================================================
    // MULTI-LAYER PERSISTENT PHOTO STORE
    // (IndexedDB + Cache API + localStorage fallback for maximum durability)
    // =========================================================================
    function updateStorageBadge(modeLabel, isSandboxed = false) {
      const badge = document.getElementById('storage-status-badge');
      if (!badge) return;
      if (isSandboxed) {
        badge.className = 'inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-semibold bg-amber-50 text-amber-800 border border-amber-200';
        badge.textContent = '⚠ Preview Sandbox (Download HTML to persist)';
        badge.title = 'This preview iframe resets storage on reload. Download index.html and open it locally or host it so photos persist permanently.';
      } else {
        badge.className = 'inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200';
        badge.textContent = `● ${modeLabel}`;
      }
    }

    function openPhotoDB() {
      return new Promise((resolve, reject) => {
        if (!('indexedDB' in window)) {
          reject(new Error('IndexedDB unavailable'));
          return;
        }
        const req = indexedDB.open(STORAGE_KEYS.IDB_NAME, 1);
        req.onupgradeneeded = (e) => {
          const db = e.target.result;
          if (!db.objectStoreNames.contains(STORAGE_KEYS.IDB_STORE)) {
            db.createObjectStore(STORAGE_KEYS.IDB_STORE);
          }
        };
        req.onsuccess = () => resolve(req.result);
        req.onerror = () => reject(req.error);
      });
    }

    async function loadAllPhotosFromDB() {
      const combinedMap = new Map();

      // Layer 1: Read from localStorage fallback first
      try {
        const rawFallback = localStorage.getItem(STORAGE_KEYS.PHOTOS_FALLBACK);
        if (rawFallback) {
          const obj = JSON.parse(rawFallback);
          Object.entries(obj).forEach(([k, v]) => {
            if (v) combinedMap.set(k, v);
          });
        }
      } catch (e) {
        console.warn('localStorage photo read skipped:', e);
      }

      // Layer 2: Read from Cache API if available
      try {
        if ('caches' in window) {
          const cache = await caches.open(STORAGE_KEYS.CACHE_NAME);
          const cachedResp = await cache.match('/__chelsea_photos_manifest__');
          if (cachedResp) {
            const obj = await cachedResp.json();
            Object.entries(obj).forEach(([k, v]) => {
              if (v) combinedMap.set(k, v);
            });
          }
        }
      } catch (e) {
        console.warn('Cache API read skipped:', e);
      }

      // Layer 3: Read from IndexedDB (primary high-capacity store)
      try {
        const db = await openPhotoDB();
        await new Promise((resolve, reject) => {
          const tx = db.transaction(STORAGE_KEYS.IDB_STORE, 'readonly');
          const store = tx.objectStore(STORAGE_KEYS.IDB_STORE);
          const cursorReq = store.openCursor();
          cursorReq.onsuccess = (e) => {
            const cursor = e.target.result;
            if (cursor) {
              if (cursor.value) combinedMap.set(cursor.key, cursor.value);
              cursor.continue();
            } else {
              resolve();
            }
          };
          cursorReq.onerror = () => reject(cursorReq.error);
        });
        db.close();
        const isInIframe = window.self !== window.top;
        updateStorageBadge('Storage Ready', isInIframe && window.location.protocol === 'about:');
      } catch (err) {
        console.warn('IndexedDB unavailable, using fallback storage:', err);
        updateStorageBadge('Fallback Storage', window.self !== window.top);
      }

      return combinedMap;
    }

    async function syncFallbackStores() {
      const obj = Object.fromEntries(state.photosMap.entries());
      // Sync to localStorage fallback (works for URLs and smaller uploads)
      try {
        localStorage.setItem(STORAGE_KEYS.PHOTOS_FALLBACK, JSON.stringify(obj));
      } catch (e) {
        // Ignore quota error in localStorage if user added dozens of large photos; IDB & Cache API still hold them
      }
      // Sync to Cache API
      try {
        if ('caches' in window) {
          const cache = await caches.open(STORAGE_KEYS.CACHE_NAME);
          await cache.put(
            '/__chelsea_photos_manifest__',
            new Response(JSON.stringify(obj), { headers: { 'Content-Type': 'application/json' } })
          );
        }
      } catch (e) {
        // Ignore if Cache API is blocked in sandboxed iframe
      }
    }

    async function savePhotoToDB(shirtId, imageVal) {
      const cleanVal = imageVal ? imageVal.trim() : '';
      if (cleanVal) {
        state.photosMap.set(shirtId, cleanVal);
      } else {
        state.photosMap.delete(shirtId);
      }

      // Persist to IndexedDB
      try {
        const db = await openPhotoDB();
        await new Promise((resolve, reject) => {
          const tx = db.transaction(STORAGE_KEYS.IDB_STORE, 'readwrite');
          const store = tx.objectStore(STORAGE_KEYS.IDB_STORE);
          if (cleanVal) {
            store.put(cleanVal, shirtId);
          } else {
            store.delete(shirtId);
          }
          tx.oncomplete = () => resolve();
          tx.onerror = () => reject(tx.error);
        });
        db.close();
      } catch (err) {
        console.warn('IndexedDB write failed, relying on fallback:', err);
      }

      // Also persist to Cache API + localStorage fallback
      await syncFallbackStores();
    }

    // =========================================================================
    // INITIALIZATION & PERSISTENCE (With Non-Destructive Seed Migration)
    // =========================================================================
    async function loadState() {
      try {
        state.photosMap = await loadAllPhotosFromDB();

        const savedShirtsRaw = localStorage.getItem(STORAGE_KEYS.SHIRTS);
        if (savedShirtsRaw) {
          const savedShirts = JSON.parse(savedShirtsRaw);
          const existingIds = new Set(savedShirts.map((s) => s.id));
          // Merge any newly added seed entries without overwriting user edits/photos
          const missingSeedEntries = DEFAULT_SHIRT_DATA.filter((seed) => !existingIds.has(seed.id));
          state.shirts = missingSeedEntries.length > 0
            ? [...savedShirts, ...structuredClone(missingSeedEntries)]
            : savedShirts;

          // Migrate any legacy inline base64 images out of localStorage into IndexedDB
          let migratedLegacyImages = false;
          for (const shirt of state.shirts) {
            if (shirt.image && shirt.image.trim()) {
              await savePhotoToDB(shirt.id, shirt.image);
              shirt.image = '';
              migratedLegacyImages = true;
            }
          }
          if (missingSeedEntries.length > 0 || migratedLegacyImages) {
            saveCatalog();
          }
        } else {
          state.shirts = structuredClone(DEFAULT_SHIRT_DATA);
          for (const shirt of state.shirts) {
            if (shirt.image && shirt.image.trim()) {
              await savePhotoToDB(shirt.id, shirt.image);
              shirt.image = '';
            }
          }
        }

        const savedOwned = localStorage.getItem(STORAGE_KEYS.OWNED);
        state.ownedIds = savedOwned ? new Set(JSON.parse(savedOwned)) : new Set();

        const savedPrefs = localStorage.getItem(STORAGE_KEYS.PREFS);
        if (savedPrefs) {
          const prefs = JSON.parse(savedPrefs);
          state.silhouetteMode = prefs.silhouetteMode !== undefined ? prefs.silhouetteMode : true;
          state.collapsedSeasons = new Set(prefs.collapsedSeasons || []);
        }
      } catch (err) {
        console.error('Failed to read localStorage:', err);
        state.shirts = structuredClone(DEFAULT_SHIRT_DATA);
        state.ownedIds = new Set();
      }
    }

    function saveCatalog() {
      try {
        // Strip heavy image payloads from localStorage metadata; IndexedDB holds all photos
        const lightweightCatalog = state.shirts.map((s) => ({ ...s, image: '' }));
        localStorage.setItem(STORAGE_KEYS.SHIRTS, JSON.stringify(lightweightCatalog));
      } catch (err) {
        showToast('Storage quota warning: export a JSON backup to preserve changes.');
      }
    }

    function saveOwned() {
      try {
        localStorage.setItem(STORAGE_KEYS.OWNED, JSON.stringify([...state.ownedIds]));
      } catch (err) {
        console.error('Failed to save owned state:', err);
      }
    }

    function savePrefs() {
      try {
        localStorage.setItem(
          STORAGE_KEYS.PREFS,
          JSON.stringify({
            silhouetteMode: state.silhouetteMode,
            collapsedSeasons: [...state.collapsedSeasons]
          })
        );
      } catch (err) {
        console.error('Failed to save prefs:', err);
      }
    }

    // =========================================================================
    // IMAGE COMPRESSION PIPELINE (Real Photos Only -> Compressed Local DataURL)
    // =========================================================================
    function compressImageFile(file, maxDimension = 720, quality = 0.82) {
      return new Promise((resolve, reject) => {
        if (!file || !file.type.startsWith('image/')) {
          reject(new Error('Please select a valid image file.'));
          return;
        }
        const reader = new FileReader();
        reader.onload = (event) => {
          const img = new Image();
          img.onload = () => {
            let { width, height } = img;
            if (width > maxDimension || height > maxDimension) {
              if (width > height) {
                height = Math.round((height * maxDimension) / width);
                width = maxDimension;
              } else {
                width = Math.round((width * maxDimension) / height);
                height = maxDimension;
              }
            }
            const canvas = document.createElement('canvas');
            canvas.width = width;
            canvas.height = height;
            const ctx = canvas.getContext('2d');
            ctx.drawImage(img, 0, 0, width, height);
            const dataUrl = canvas.toDataURL('image/jpeg', quality);
            resolve(dataUrl);
          };
          img.onerror = () => reject(new Error('Could not decode image file.'));
          img.src = event.target.result;
        };
        reader.onerror = () => reject(new Error('Failed to read file.'));
        reader.readAsDataURL(file);
      });
    }

    async function handlePhotoFileAssigned(shirtId, file) {
      try {
        const dataUrl = await compressImageFile(file);
        if (shirtId === '__MODAL__') {
          document.getElementById('form-image-url').value = dataUrl;
          updateModalPreview(dataUrl);
          showToast('Photo attached — click Save Shirt to apply');
          return;
        }
        const shirt = state.shirts.find((s) => s.id === shirtId);
        if (!shirt) return;
        await savePhotoToDB(shirt.id, dataUrl);
        renderApp();
        showToast(`Photo saved to ${shirt.name}`);
      } catch (err) {
        showToast(err.message || 'Image upload failed');
      }
    }

    // =========================================================================
    // HELPERS & BADGE STYLING
    // =========================================================================
    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function getTypeBadgeClasses(type) {
      switch (type) {
        case 'Home':
          return 'bg-chelsea-light text-chelsea-blue border-blue-200';
        case 'Away':
          return 'bg-amber-50 text-amber-800 border-amber-200';
        case 'Third':
          return 'bg-emerald-50 text-emerald-800 border-emerald-200';
        case 'Goalkeeper':
          return 'bg-purple-50 text-purple-800 border-purple-200';
        case 'Training':
          return 'bg-slate-100 text-slate-700 border-slate-200';
        case 'Special':
          return 'bg-yellow-50 text-yellow-800 border-yellow-300';
        default:
          return 'bg-slate-100 text-slate-700 border-slate-200';
      }
    }

    function showToast(message) {
      const toast = document.getElementById('toast');
      toast.textContent = message;
      toast.classList.remove('opacity-0', 'translate-y-2');
      toast.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(toast._timer);
      toast._timer = setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-2');
        toast.classList.remove('opacity-100', 'translate-y-0');
      }, 2400);
    }

    // =========================================================================
    // RENDERING ENGINE
    // =========================================================================
    function getFilteredShirts() {
      const q = state.filters.search.trim().toLowerCase();
      return state.shirts.filter((shirt) => {
        const isOwned = state.ownedIds.has(shirt.id);
        if (state.filters.status === 'owned' && !isOwned) return false;
        if (state.filters.status === 'missing' && isOwned) return false;
        if (state.filters.type !== 'All' && shirt.type !== state.filters.type) return false;

        if (q) {
          const haystack = [
            shirt.season,
            shirt.name,
            shirt.type,
            shirt.manufacturer,
            shirt.sponsor,
            shirt.notes
          ]
            .join(' ')
            .toLowerCase();
          if (!haystack.includes(q)) return false;
        }
        return true;
      });
    }

    function groupShirtsBySeason(shirts) {
      const map = new Map();
      shirts.forEach((shirt) => {
        if (!map.has(shirt.season)) map.set(shirt.season, []);
        map.get(shirt.season).push(shirt);
      });
      // Sort seasons descending (e.g., 2024–25 first)
      return [...map.entries()].sort((a, b) => b[0].localeCompare(a[0], undefined, { numeric: true }));
    }

    function renderGlobalProgress() {
      const total = state.shirts.length;
      const ownedCount = state.shirts.filter((s) => state.ownedIds.has(s.id)).length;
      const pct = total > 0 ? Math.round((ownedCount / total) * 100) : 0;

      document.getElementById('global-progress-text').textContent = `${ownedCount} / ${total} (${pct}%)`;
      document.getElementById('global-progress-bar').style.width = `${pct}%`;

      // Update silhouette mode UI
      document.body.classList.toggle('silhouette-active', state.silhouetteMode);
      document.getElementById('silhouette-state-label').textContent = state.silhouetteMode ? 'ON' : 'OFF';
      const dot = document.getElementById('silhouette-dot');
      dot.className = state.silhouetteMode
        ? 'w-2 h-2 rounded-full bg-chelsea-blue'
        : 'w-2 h-2 rounded-full bg-slate-300';
    }

    function renderSeasonJumpSelect(seasonGroups) {
      const select = document.getElementById('season-jump-select');
      const currentVal = select.value;
      select.innerHTML = '<option value="">Jump to season...</option>';
      seasonGroups.forEach(([season, items]) => {
        const ownedInSeason = items.filter((s) => state.ownedIds.has(s.id)).length;
        const opt = document.createElement('option');
        opt.value = `season-${season}`;
        opt.textContent = `${season} (${ownedInSeason}/${items.length})`;
        select.appendChild(opt);
      });
      if ([...select.options].some((o) => o.value === currentVal)) {
        select.value = currentVal;
      }
    }

    function renderApp() {
      renderGlobalProgress();

      const filtered = getFilteredShirts();
      const allSeasonGroups = groupShirtsBySeason(state.shirts);
      const filteredSeasonGroups = groupShirtsBySeason(filtered);

      renderSeasonJumpSelect(filteredSeasonGroups);

      const container = document.getElementById('seasons-container');
      const emptyState = document.getElementById('empty-state');

      if (filteredSeasonGroups.length === 0) {
        container.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');

      // Map total season counts so header shows true season completion even while filtered
      const fullSeasonTotals = new Map();
      allSeasonGroups.forEach(([season, items]) => {
        const owned = items.filter((s) => state.ownedIds.has(s.id)).length;
        fullSeasonTotals.set(season, { owned, total: items.length });
      });

      container.innerHTML = filteredSeasonGroups
        .map(([season, items]) => {
          const stats = fullSeasonTotals.get(season) || { owned: 0, total: items.length };
          const pct = stats.total > 0 ? Math.round((stats.owned / stats.total) * 100) : 0;
          const isCollapsed = state.collapsedSeasons.has(season);
          const isComplete = stats.total > 0 && stats.owned === stats.total;

          return `
            <section id="season-${escapeHtml(season)}" class="scroll-mt-36">
              <!-- Season Header Bar -->
              <div class="bg-white border border-slate-200 rounded-xl px-4 py-3 mb-3 flex flex-wrap items-center justify-between gap-3 shadow-2xs">
                <button
                  type="button"
                  data-toggle-season="${escapeHtml(season)}"
                  class="flex items-center gap-2.5 text-left group cursor-pointer"
                >
                  <svg class="w-4 h-4 text-slate-400 group-hover:text-slate-700 transition-transform ${isCollapsed ? '-rotate-90' : ''}" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 8.25l-7.5 7.5-7.5-7.5" />
                  </svg>
                  <h2 class="text-base font-extrabold tracking-tight text-slate-900">
                    ${escapeHtml(season)} Season
                  </h2>
                  ${
                    isComplete
                      ? `<span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[11px] font-bold bg-emerald-50 text-emerald-700 border border-emerald-200">✓ Complete</span>`
                      : ''
                  }
                </button>

                <!-- Season Progress Counter & Bar -->
                <div class="flex items-center gap-3 ml-auto">
                  <span class="font-mono text-xs font-semibold ${isComplete ? 'text-emerald-700' : 'text-slate-600'}">
                    ${stats.owned} / ${stats.total} owned
                  </span>
                  <div class="w-24 sm:w-32 h-2 bg-slate-100 rounded-full overflow-hidden border border-slate-200/60">
                    <div
                      class="h-full rounded-full transition-all duration-300 ${isComplete ? 'bg-emerald-500' : 'bg-chelsea-blue'}"
                      style="width: ${pct}%"
                    ></div>
                  </div>
                </div>
              </div>

              <!-- Shirt Cards Grid -->
              <div class="${isCollapsed ? 'hidden' : 'grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-3 sm:gap-4'}">
                ${items.map((shirt) => renderShirtCard(shirt)).join('')}
              </div>
            </section>
          `;
        })
        .join('');
    }

    function renderShirtCard(shirt) {
      const isOwned = state.ownedIds.has(shirt.id);
      const photoSrc = state.photosMap.get(shirt.id) || shirt.image || '';
      const hasPhoto = Boolean(photoSrc && photoSrc.trim().length > 0);
      const typeClasses = getTypeBadgeClasses(shirt.type);

      return `
        <article
          data-shirt-id="${escapeHtml(shirt.id)}"
          data-owned="${isOwned}"
          class="shirt-card group relative bg-white rounded-xl border transition-all duration-150 flex flex-col overflow-hidden select-none cursor-pointer ${
            isOwned
              ? 'border-chelsea-blue/70 ring-1 ring-chelsea-blue/20 shadow-xs'
              : 'border-slate-200 hover:border-slate-300 hover:shadow-xs'
          }"
        >
          <!-- Top Meta Strip: Kit Type Pill + Owned Status Indicator -->
          <div class="px-2.5 pt-2.5 pb-1.5 flex items-center justify-between gap-1.5">
            <span class="inline-flex items-center px-2 py-0.5 rounded-md text-[10px] font-bold uppercase tracking-wide border ${typeClasses}">
              ${escapeHtml(shirt.type)}
            </span>

            <!-- Collected Check Badge -->
            <span
              class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-bold transition ${
                isOwned
                  ? 'bg-chelsea-blue text-white'
                  : 'bg-slate-100 text-slate-400 group-hover:bg-slate-200 group-hover:text-slate-600'
              }"
            >
              ${
                isOwned
                  ? `<svg class="w-2.5 h-2.5" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4.5 12.75l6 6 9-13.5"/></svg> OWNED`
                  : `MISSING`
              }
            </span>
          </div>

          <!-- Photo Viewport (4:5 collector frame) -->
          <div
            data-dropzone-id="${escapeHtml(shirt.id)}"
            class="photo-dropzone relative mx-2.5 aspect-square rounded-lg border overflow-hidden flex items-center justify-center transition ${
              hasPhoto
                ? 'bg-slate-50/70 border-slate-100'
                : 'bg-slate-50 border-dashed border-slate-300 hover:border-chelsea-blue/60'
            }"
          >
            ${
              hasPhoto
                ? `
                  <img
                    src="${escapeHtml(photoSrc)}"
                    alt="${escapeHtml(shirt.name)}"
                    loading="lazy"
                    onerror="this.closest('.photo-dropzone').dataset.broken='true'; this.style.display='none'; this.nextElementSibling.classList.remove('hidden');"
                    class="shirt-photo-img w-full h-full object-contain p-2 group-hover:scale-[1.03]"
                  />
                  <!-- Fallback if external URL fails to load -->
                  <div class="hidden text-center p-3">
                    <p class="text-[11px] font-bold text-red-600">Image failed to load</p>
                    <button type="button" data-action="edit-shirt" data-id="${escapeHtml(shirt.id)}" class="mt-1.5 px-2 py-1 rounded bg-white border border-slate-200 text-[10px] font-semibold text-slate-700 hover:bg-slate-50">
                      Fix Photo URL
                    </button>
                  </div>
                  <!-- Subtle hover action bar to replace photo or edit details -->
                  <div class="opacity-0 group-hover:opacity-100 transition-opacity absolute bottom-1.5 right-1.5 flex items-center gap-1">
                    <button
                      type="button"
                      data-action="upload-photo"
                      data-id="${escapeHtml(shirt.id)}"
                      title="Replace with uploaded photo"
                      class="px-2 py-1 rounded-md bg-white/95 border border-slate-200 shadow-xs text-[10px] font-semibold text-slate-700 hover:text-chelsea-blue cursor-pointer"
                    >
                      Replace
                    </button>
                    <button
                      type="button"
                      data-action="edit-shirt"
                      data-id="${escapeHtml(shirt.id)}"
                      title="Edit shirt details or URL"
                      class="p-1 rounded-md bg-white/95 border border-slate-200 shadow-xs text-slate-600 hover:text-chelsea-blue cursor-pointer"
                    >
                      <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M16.862 4.487l1.687-1.688a1.875 1.875 0 112.652 2.652L10.582 16.07a4.5 4.5 0 01-1.897 1.13L6 18l.8-2.685a4.5 4.5 0 011.13-1.897l8.932-8.931z" />
                      </svg>
                    </button>
                  </div>
                `
                : `
                  <!-- Honest, Clearly Labelled "Photo Needed" Collector Slot -->
                  <div class="w-full h-full p-2.5 flex flex-col items-center justify-center text-center">
                    <div class="w-8 h-8 rounded-full bg-white border border-slate-200 text-slate-400 flex items-center justify-center mb-1.5 shadow-2xs">
                      <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6.827 6.175A2.31 2.31 0 015.186 7.23c-.38.054-.757.112-1.134.175C2.999 7.58 2.25 8.507 2.25 9.574V18a2.25 2.25 0 002.25 2.25h15A2.25 2.25 0 0021.75 18V9.574c0-1.067-.75-1.994-1.802-2.169a47.865 47.865 0 00-1.134-.175 2.31 2.31 0 01-1.64-1.055l-.822-1.316a2.192 2.192 0 00-1.736-1.039 48.774 48.774 0 00-5.232 0 2.192 2.192 0 00-1.736 1.039l-.821 1.316z" />
                        <path stroke-linecap="round" stroke-linejoin="round" d="M16.5 12.75a4.5 4.5 0 11-9 0 4.5 4.5 0 019 0z" />
                      </svg>
                    </div>
                    <span class="font-mono text-[10px] font-semibold uppercase tracking-wider text-slate-500">
                      Photo Needed
                    </span>
                    <span class="text-[10px] text-slate-400 mt-0.5 leading-tight">
                      Drop real photo or add below
                    </span>
                    <div class="mt-2 flex items-center gap-1.5">
                      <button
                        type="button"
                        data-action="upload-photo"
                        data-id="${escapeHtml(shirt.id)}"
                        class="px-2 py-1 rounded-md bg-white border border-slate-200 hover:border-chelsea-blue hover:text-chelsea-blue text-[10px] font-semibold text-slate-700 shadow-2xs transition cursor-pointer"
                      >
                        Upload
                      </button>
                      <button
                        type="button"
                        data-action="edit-shirt"
                        data-id="${escapeHtml(shirt.id)}"
                        class="px-2 py-1 rounded-md bg-white border border-slate-200 hover:border-chelsea-blue hover:text-chelsea-blue text-[10px] font-semibold text-slate-700 shadow-2xs transition cursor-pointer"
                      >
                        Paste URL
                      </button>
                    </div>
                  </div>
                `
            }
          </div>

          <!-- Card Footer Details -->
          <div class="p-2.5 pt-2 flex-1 flex flex-col justify-between">
            <div>
              <div class="flex items-start justify-between gap-1">
                <h3 class="text-xs font-bold text-slate-900 leading-snug line-clamp-2">
                  ${escapeHtml(shirt.name)}
                </h3>
                ${
                  !hasPhoto
                    ? `<button
                        type="button"
                        data-action="edit-shirt"
                        data-id="${escapeHtml(shirt.id)}"
                        title="Edit shirt details"
                        class="text-slate-400 hover:text-chelsea-blue p-0.5 flex-shrink-0 cursor-pointer"
                      >
                        <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                          <path stroke-linecap="round" stroke-linejoin="round" d="M16.862 4.487l1.687-1.688a1.875 1.875 0 112.652 2.652L10.582 16.07a4.5 4.5 0 01-1.897 1.13L6 18l.8-2.685a4.5 4.5 0 011.13-1.897l8.932-8.931z" />
                        </svg>
                      </button>`
                    : ''
                }
              </div>
              <p class="text-[11px] text-slate-500 mt-0.5 truncate">
                ${escapeHtml(shirt.manufacturer || 'Unknown Maker')}${shirt.sponsor ? ` · ${escapeHtml(shirt.sponsor)}` : ''}
              </p>
            </div>

            ${
              !shirt.verified
                ? `<div class="mt-2 pt-1.5 border-t border-slate-100 flex items-center justify-between">
                    <span class="inline-flex items-center gap-1 text-[10px] font-semibold text-amber-700 bg-amber-50 border border-amber-200 px-1.5 py-0.5 rounded">
                      ⚠ Verify Entry
                    </span>
                    <button type="button" data-action="edit-shirt" data-id="${escapeHtml(shirt.id)}" class="text-[10px] font-semibold text-slate-400 hover:text-slate-700 underline cursor-pointer">
                      Edit
                    </button>
                  </div>`
                : shirt.notes
                ? `<p class="mt-1.5 text-[10px] text-slate-400 line-clamp-1" title="${escapeHtml(shirt.notes)}">${escapeHtml(shirt.notes)}</p>`
                : ''
            }
          </div>
        </article>
      `;
    }

    // =========================================================================
    // MODAL & FORM HANDLERS
    // =========================================================================
    function openShirtModal(shirtId = null) {
      const modal = document.getElementById('edit-modal');
      const titleEl = document.getElementById('edit-modal-title');
      const deleteBtn = document.getElementById('btn-delete-shirt');

      if (shirtId) {
        const shirt = state.shirts.find((s) => s.id === shirtId);
        if (!shirt) return;
        const currentPhoto = state.photosMap.get(shirt.id) || shirt.image || '';
        titleEl.textContent = `Edit Shirt — ${shirt.season}`;
        document.getElementById('form-shirt-id').value = shirt.id;
        document.getElementById('form-season').value = shirt.season;
        document.getElementById('form-type').value = shirt.type;
        document.getElementById('form-name').value = shirt.name;
        document.getElementById('form-manufacturer').value = shirt.manufacturer || '';
        document.getElementById('form-sponsor').value = shirt.sponsor || '';
        document.getElementById('form-image-url').value = currentPhoto;
        document.getElementById('form-notes').value = shirt.notes || '';
        document.getElementById('form-verified').checked = Boolean(shirt.verified);
        updateModalPreview(currentPhoto);
        deleteBtn.classList.remove('hidden');
      } else {
        titleEl.textContent = 'Add New Chelsea Shirt';
        document.getElementById('edit-shirt-form').reset();
        document.getElementById('form-shirt-id').value = '';
        document.getElementById('form-verified').checked = true;
        updateModalPreview('');
        deleteBtn.classList.add('hidden');
      }

      modal.classList.remove('hidden');
    }

    function updateModalPreview(url) {
      const wrap = document.getElementById('modal-image-preview-wrap');
      const img = document.getElementById('modal-image-preview');
      if (url && url.trim()) {
        img.src = url.trim();
        wrap.classList.remove('hidden');
      } else {
        img.src = '';
        wrap.classList.add('hidden');
      }
    }

    function closeAllModals() {
      document.getElementById('edit-modal').classList.add('hidden');
      document.getElementById('backup-modal').classList.add('hidden');
    }

    // =========================================================================
    // EVENT DELEGATION & WIRING
    // =========================================================================
    function bindEvents() {
      const seasonsContainer = document.getElementById('seasons-container');
      const fileInput = document.getElementById('photo-file-input');

      // Card Click (Toggle Owned) & Card Action Buttons
      seasonsContainer.addEventListener('click', (e) => {
        // 1. Season collapse toggle
        const seasonToggle = e.target.closest('[data-toggle-season]');
        if (seasonToggle) {
          const season = seasonToggle.dataset.toggleSeason;
          if (state.collapsedSeasons.has(season)) {
            state.collapsedSeasons.delete(season);
          } else {
            state.collapsedSeasons.add(season);
          }
          savePrefs();
          renderApp();
          return;
        }

        // 2. Action buttons inside card (Upload Photo / Edit Shirt)
        const actionBtn = e.target.closest('[data-action]');
        if (actionBtn) {
          e.stopPropagation();
          const action = actionBtn.dataset.action;
          const id = actionBtn.dataset.id;
          if (action === 'upload-photo') {
            state.activeUploadTargetId = id;
            fileInput.value = '';
            fileInput.click();
          } else if (action === 'edit-shirt') {
            openShirtModal(id);
          }
          return;
        }

        // 3. Clicking the shirt card itself toggles Owned / Missing
        const card = e.target.closest('.shirt-card');
        if (card) {
          const id = card.dataset.shirtId;
          if (state.ownedIds.has(id)) {
            state.ownedIds.delete(id);
          } else {
            state.ownedIds.add(id);
          }
          saveOwned();
          renderApp();
          // Re-apply subtle pop animation on newly rendered card
          const updatedCard = document.querySelector(`.shirt-card[data-shirt-id="${CSS.escape(id)}"]`);
          if (updatedCard) {
            updatedCard.classList.add('animate-collect');
          }
        }
      });

      // Drag-and-Drop real photos directly onto any shirt card photo slot
      seasonsContainer.addEventListener('dragover', (e) => {
        const dropzone = e.target.closest('.photo-dropzone');
        if (dropzone) {
          e.preventDefault();
          dropzone.classList.add('drop-active');
        }
      });

      seasonsContainer.addEventListener('dragleave', (e) => {
        const dropzone = e.target.closest('.photo-dropzone');
        if (dropzone) {
          dropzone.classList.remove('drop-active');
        }
      });

      seasonsContainer.addEventListener('drop', (e) => {
        const dropzone = e.target.closest('.photo-dropzone');
        if (!dropzone) return;
        e.preventDefault();
        dropzone.classList.remove('drop-active');
        const file = e.dataTransfer?.files?.[0];
        if (file) {
          handlePhotoFileAssigned(dropzone.dataset.dropzoneId, file);
        }
      });

      // File Input change handler
      fileInput.addEventListener('change', (e) => {
        const file = e.target.files?.[0];
        if (file && state.activeUploadTargetId) {
          handlePhotoFileAssigned(state.activeUploadTargetId, file);
        }
      });

      // Silhouette / Dim Missing Toggle
      document.getElementById('btn-silhouette-toggle').addEventListener('click', () => {
        state.silhouetteMode = !state.silhouetteMode;
        savePrefs();
        renderGlobalProgress();
      });

      // Search Input
      const searchInput = document.getElementById('search-input');
      const clearSearchBtn = document.getElementById('btn-clear-search');
      searchInput.addEventListener('input', (e) => {
        state.filters.search = e.target.value;
        clearSearchBtn.classList.toggle('hidden', !state.filters.search);
        renderApp();
      });
      clearSearchBtn.addEventListener('click', () => {
        searchInput.value = '';
        state.filters.search = '';
        clearSearchBtn.classList.add('hidden');
        renderApp();
      });

      // Status Pills (All / Owned / Missing)
      document.getElementById('status-filter-group').addEventListener('click', (e) => {
        const btn = e.target.closest('.status-pill');
        if (!btn) return;
        state.filters.status = btn.dataset.status;
        document.querySelectorAll('.status-pill').forEach((el) => {
          const active = el.dataset.status === state.filters.status;
          el.className = active
            ? 'status-pill px-2.5 py-1 rounded-md text-xs font-semibold bg-white text-slate-900 shadow-2xs transition cursor-pointer'
            : 'status-pill px-2.5 py-1 rounded-md text-xs font-semibold text-slate-600 hover:text-slate-900 transition cursor-pointer';
        });
        renderApp();
      });

      // Type Pills (All Types / Home / Away / Third / Goalkeeper / Training / Special)
      document.getElementById('type-filter-group').addEventListener('click', (e) => {
        const btn = e.target.closest('.type-pill');
        if (!btn) return;
        state.filters.type = btn.dataset.type;
        document.querySelectorAll('.type-pill').forEach((el) => {
          const active = el.dataset.type === state.filters.type;
          el.className = active
            ? 'type-pill px-2.5 py-1 rounded-full text-xs font-semibold bg-chelsea-blue text-white transition cursor-pointer'
            : 'type-pill px-2.5 py-1 rounded-full text-xs font-medium bg-white border border-slate-200 text-slate-600 hover:border-slate-300 transition cursor-pointer';
        });
        renderApp();
      });

      // Season Jump Dropdown
      document.getElementById('season-jump-select').addEventListener('change', (e) => {
        const targetId = e.target.value;
        if (!targetId) return;
        const seasonName = targetId.replace(/^season-/, '');
        if (state.collapsedSeasons.has(seasonName)) {
          state.collapsedSeasons.delete(seasonName);
          savePrefs();
          renderApp();
        }
        const sectionEl = document.getElementById(targetId);
        if (sectionEl) {
          sectionEl.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }
      });

      // Expand / Collapse All Seasons
      document.getElementById('btn-expand-all').addEventListener('click', () => {
        state.collapsedSeasons.clear();
        savePrefs();
        renderApp();
      });
      document.getElementById('btn-collapse-all').addEventListener('click', () => {
        state.shirts.forEach((s) => state.collapsedSeasons.add(s.season));
        savePrefs();
        renderApp();
      });

      // Reset Filters Button in Empty State
      document.getElementById('btn-reset-filters').addEventListener('click', () => {
        state.filters = { search: '', status: 'all', type: 'All' };
        searchInput.value = '';
        clearSearchBtn.classList.add('hidden');
        document.querySelectorAll('.status-pill').forEach((el) => {
          el.className =
            el.dataset.status === 'all'
              ? 'status-pill px-2.5 py-1 rounded-md text-xs font-semibold bg-white text-slate-900 shadow-2xs transition cursor-pointer'
              : 'status-pill px-2.5 py-1 rounded-md text-xs font-semibold text-slate-600 hover:text-slate-900 transition cursor-pointer';
        });
        document.querySelectorAll('.type-pill').forEach((el) => {
          el.className =
            el.dataset.type === 'All'
              ? 'type-pill px-2.5 py-1 rounded-full text-xs font-semibold bg-chelsea-blue text-white transition cursor-pointer'
              : 'type-pill px-2.5 py-1 rounded-full text-xs font-medium bg-white border border-slate-200 text-slate-600 hover:border-slate-300 transition cursor-pointer';
        });
        renderApp();
      });

      // Add Shirt Modal Trigger
      document.getElementById('btn-open-add-modal').addEventListener('click', () => openShirtModal(null));

      // Modal Upload File Button
      document.getElementById('btn-modal-upload-file').addEventListener('click', () => {
        state.activeUploadTargetId = '__MODAL__';
        fileInput.value = '';
        fileInput.click();
      });

      // Modal URL live preview & clear button
      document.getElementById('form-image-url').addEventListener('input', (e) => {
        updateModalPreview(e.target.value);
      });
      document.getElementById('btn-clear-modal-photo').addEventListener('click', () => {
        document.getElementById('form-image-url').value = '';
        updateModalPreview('');
      });

      // Save Shirt Form Submit (Add or Update)
      document.getElementById('edit-shirt-form').addEventListener('submit', async (e) => {
        e.preventDefault();
        const existingId = document.getElementById('form-shirt-id').value;
        const photoValue = document.getElementById('form-image-url').value.trim();
        const payload = {
          season: document.getElementById('form-season').value.trim(),
          type: document.getElementById('form-type').value,
          name: document.getElementById('form-name').value.trim(),
          manufacturer: document.getElementById('form-manufacturer').value.trim(),
          sponsor: document.getElementById('form-sponsor').value.trim(),
          image: '', // Stored in IndexedDB rather than localStorage
          notes: document.getElementById('form-notes').value.trim(),
          verified: document.getElementById('form-verified').checked
        };

        if (existingId) {
          const idx = state.shirts.findIndex((s) => s.id === existingId);
          if (idx !== -1) {
            state.shirts[idx] = { ...state.shirts[idx], ...payload };
          }
          await savePhotoToDB(existingId, photoValue);
          showToast('Shirt updated');
        } else {
          const newId = `${payload.season}-${payload.type}-${Date.now()}`.toLowerCase().replace(/\s+/g, '-');
          state.shirts.unshift({ id: newId, ...payload });
          await savePhotoToDB(newId, photoValue);
          showToast('New shirt added to locker');
        }

        saveCatalog();
        closeAllModals();
        renderApp();
      });

      // Delete Shirt Entry
      document.getElementById('btn-delete-shirt').addEventListener('click', async () => {
        const id = document.getElementById('form-shirt-id').value;
        if (!id) return;
        state.shirts = state.shirts.filter((s) => s.id !== id);
        state.ownedIds.delete(id);
        await savePhotoToDB(id, '');
        saveCatalog();
        saveOwned();
        closeAllModals();
        renderApp();
        showToast('Shirt entry removed');
      });

      // Backup Modal Triggers
      document.getElementById('btn-open-backup-modal').addEventListener('click', () => {
        document.getElementById('backup-modal').classList.remove('hidden');
      });

      document.getElementById('btn-export-json').addEventListener('click', () => {
        const shirtsWithPhotos = state.shirts.map((s) => ({
          ...s,
          image: state.photosMap.get(s.id) || s.image || ''
        }));
        const exportObj = {
          exportedAt: new Date().toISOString(),
          ownedIds: [...state.ownedIds],
          shirts: shirtsWithPhotos
        };
        const blob = new Blob([JSON.stringify(exportObj, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `chelsea-shirt-locker-${new Date().toISOString().slice(0, 10)}.json`;
        a.click();
        URL.revokeObjectURL(url);
        showToast('JSON backup downloaded');
      });

      document.getElementById('import-json-input').addEventListener('change', (e) => {
        const file = e.target.files?.[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = async (ev) => {
          try {
            const parsed = JSON.parse(ev.target.result);
            if (!Array.isArray(parsed.shirts)) throw new Error('Invalid backup format');
            for (const shirt of parsed.shirts) {
              if (shirt.image && shirt.image.trim()) {
                await savePhotoToDB(shirt.id, shirt.image);
              }
            }
            state.shirts = parsed.shirts.map((s) => ({ ...s, image: '' }));
            state.ownedIds = new Set(Array.isArray(parsed.ownedIds) ? parsed.ownedIds : []);
            saveCatalog();
            saveOwned();
            closeAllModals();
            renderApp();
            showToast(`Imported ${state.shirts.length} shirts successfully`);
          } catch (err) {
            showToast('Invalid JSON backup file');
          }
        };
        reader.readAsText(file);
      });

      document.getElementById('btn-reset-default-data').addEventListener('click', () => {
        state.shirts = structuredClone(DEFAULT_SHIRT_DATA);
        state.ownedIds = new Set();
        saveCatalog();
        saveOwned();
        closeAllModals();
        renderApp();
        showToast('Catalog reset to default seed data');
      });

      // Close Modals on X button or backdrop click
      document.querySelectorAll('.close-modal').forEach((btn) => {
        btn.addEventListener('click', closeAllModals);
      });
      ['edit-modal', 'backup-modal'].forEach((modalId) => {
        document.getElementById(modalId).addEventListener('click', (e) => {
          if (e.target.id === modalId) closeAllModals();
        });
      });
    }

    // Boot Application
    window.addEventListener('DOMContentLoaded', async () => {
      await loadState();
      bindEvents();
      renderApp();
    });
  </script>
</body>
</html>
