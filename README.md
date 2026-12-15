<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sổ Ghi Chú Cá Nhân — Không Gian Thư Viện Ấm Áp</title>

  <!-- Google Fonts: Merriweather & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Merriweather:ital,wght@0,400;0,700;1,400&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap"
    rel="stylesheet"
  />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            serif: ['"Merriweather"', 'Georgia', 'serif'],
            sans: ['"Plus Jakarta Sans"', 'system-ui', 'sans-serif'],
          },
          colors: {
            cream: '#FDFBF7',
            ivory: '#F6F1E7',
            moss: '#2D3A2F',
            mossLight: '#3E5041',
            coffee: '#241B16',
            coffeeSoft: '#6E6056',
            darkBg: '#171210',
            darkSidebar: '#1E1714',
            darkCard: '#251D19',
          },
        },
      },
    };
  </script>

  <style>
    body {
      font-family: 'Plus Jakarta Sans', system-ui, sans-serif;
    }
    .font-heading {
      font-family: 'Merriweather', Georgia, serif;
    }
    /* Thanh cuộn tinh tế */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(110, 96, 86, 0.25);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgba(110, 96, 86, 0.45);
    }
    /* Màu giấy nhãn ghi chú (Chế độ Sáng & Tối) */
    .paper-cream { background-color: #FFFFFF; }
    .paper-moss { background-color: #F2F6F2; }
    .paper-amber { background-color: #FBF5E6; }
    .paper-rose { background-color: #FAF0ED; }
    .paper-mist { background-color: #F2F4F6; }

    .dark .paper-cream { background-color: #251D19; }
    .dark .paper-moss { background-color: #1F2921; }
    .dark .paper-amber { background-color: #2B2418; }
    .dark .paper-rose { background-color: #2B201E; }
    .dark .paper-mist { background-color: #212428; }

    /* Hiệu ứng nhẹ nhàng */
    .fade-in {
      animation: fadeIn 0.2s ease-out;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>

<body class="bg-cream text-coffee dark:bg-darkBg dark:text-[#F2EBE1] antialiased transition-colors duration-200 selection:bg-moss/20 dark:selection:bg-[#7CA082]/30">

  <!-- Khung ứng dụng toàn màn hình -->
  <div class="h-screen flex flex-col overflow-hidden">

    <!-- Thanh tiêu đề tối giản -->
    <header class="h-14 shrink-0 border-b border-[#E8E0D2] dark:border-[#342923] bg-[#FDFBF7]/90 dark:bg-darkBg/90 backdrop-blur-sm px-4 lg:px-6 flex items-center justify-between z-20">
      <div class="flex items-center gap-3">
        <!-- Nút quay lại danh sách trên mobile -->
        <button id="mobileBackBtn" class="hidden md:hidden p-1.5 rounded-lg hover:bg-ivory dark:hover:bg-darkCard text-coffeeSoft dark:text-[#B8ABA0]" title="Danh sách ghi chú">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
        </button>

        <div class="w-8 h-8 rounded-xl bg-moss text-[#FDFBF7] dark:bg-[#4A634E] flex items-center justify-center shadow-sm">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/>
          </svg>
        </div>
        <div>
          <h1 class="font-heading text-base sm:text-lg font-bold tracking-tight leading-none">Sổ Ghi Chú Cá Nhân</h1>
          <p class="text-[11px] text-coffeeSoft dark:text-[#A99B8F] hidden sm:block mt-0.5">Góc lưu trữ tri thức &amp; nhịp sống an yên</p>
        </div>
      </div>

      <!-- Các nút điều hướng gọn gàng bên phải -->
      <div class="flex items-center gap-2">
        <!-- Trạng thái báo thức đang bật (nếu có) -->
        <button id="activeAlarmsBtn" class="hidden items-center gap-1.5 px-2.5 py-1.5 rounded-xl text-xs font-medium bg-amber-100/80 text-amber-900 dark:bg-amber-900/30 dark:text-amber-200 hover:opacity-90 transition" title="Xem báo thức đang đặt">
          <svg class="w-3.5 h-3.5 animate-pulse" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
          <span id="activeAlarmsCount">0</span>
        </button>

        <!-- Nút mở Tờ lịch & Ngày lễ Việt Nam -->
        <button id="openCalendarBtn" class="flex items-center gap-2 px-3 py-1.5 rounded-xl text-xs font-medium border border-[#E5DCCD] dark:border-[#3A2E27] bg-ivory/70 dark:bg-darkCard hover:bg-ivory dark:hover:bg-[#312620] transition">
          <svg class="w-4 h-4 text-moss dark:text-[#86A98B]" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"/>
          </svg>
          <span id="headerTodayText">Lịch &amp; Nghỉ lễ VN</span>
        </button>

        <!-- Nút chuyển Sáng / Tối -->
        <button id="themeToggleBtn" class="p-2 rounded-xl border border-[#E5DCCD] dark:border-[#3A2E27] bg-ivory/60 dark:bg-darkCard hover:bg-ivory dark:hover:bg-[#312620] text-coffeeSoft dark:text-[#D5C9BE] transition" title="Chuyển chế độ Sáng / Tối">
          <svg id="sunIcon" class="w-4 h-4 hidden dark:block" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"/></svg>
          <svg id="moonIcon" class="w-4 h-4 block dark:hidden" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"/></svg>
        </button>
      </div>
    </header>

    <!-- Nội dung chính 2 cột -->
    <div class="flex-1 flex overflow-hidden relative">

      <!-- CỘT TRÁI: Danh sách ghi chú -->
      <aside id="sidebarPanel" class="w-full md:w-80 lg:w-[340px] shrink-0 border-r border-[#E8E0D2] dark:border-[#342923] bg-[#F7F3EB] dark:bg-darkSidebar flex flex-col h-full transition-all">

        <!-- Tạo mới & Tìm kiếm -->
        <div class="p-4 space-y-3 border-b border-[#EAE2D4] dark:border-[#2E241F]">
          <button id="newNoteBtn" class="w-full py-2.5 px-4 rounded-xl bg-moss hover:bg-mossLight dark:bg-[#49634D] dark:hover:bg-[#56745B] text-[#FDFBF7] font-medium text-sm flex items-center justify-center gap-2 shadow-sm transition active:scale-[0.99]">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4"/></svg>
            <span>Tạo ghi chú mới</span>
          </button>

          <!-- Ô tìm kiếm -->
          <div class="relative">
            <svg class="w-4 h-4 absolute left-3 top-1/2 -translate-y-1/2 text-coffeeSoft/70 dark:text-[#8E8176]" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/>
            </svg>
            <input
              id="searchInput"
              type="text"
              placeholder="Tìm tiêu đề, nội dung, #thẻ..."
              class="w-full pl-9 pr-8 py-2 text-sm rounded-xl bg-white/80 dark:bg-darkCard border border-[#E5DCCD] dark:border-[#382D26] focus:outline-none focus:ring-2 focus:ring-moss/30 dark:focus:ring-[#6F9075]/40 placeholder:text-coffeeSoft/60 dark:placeholder:text-[#82756B]"
            />
            <button id="clearSearchBtn" class="hidden absolute right-2.5 top-1/2 -translate-y-1/2 text-coffeeSoft/70 hover:text-coffee dark:text-[#9A8D82]" title="Xóa tìm kiếm">
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
          </div>

          <!-- Bộ lọc nhãn chủ đề -->
          <div class="flex flex-wrap gap-1.5" id="topicFilters">
            <!-- Render bằng JS -->
          </div>

          <!-- Bộ lọc màu giấy & Ghi chú đã ghim -->
          <div class="flex items-center justify-between pt-0.5">
            <div class="flex items-center gap-1.5" id="colorFilters" title="Lọc theo màu thẻ giấy">
              <!-- Render bằng JS -->
            </div>
            <button id="pinFilterBtn" class="text-[11px] font-medium px-2.5 py-1 rounded-lg border border-transparent text-coffeeSoft dark:text-[#A99B8F] hover:bg-black/5 dark:hover:bg-white/5 flex items-center gap-1 transition">
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.197-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.784-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z"/></svg>
              <span>Đã ghim</span>
            </button>
          </div>
        </div>

        <!-- Danh sách thẻ ghi chú -->
        <div id="notesList" class="flex-1 overflow-y-auto p-3 space-y-2">
          <!-- Render bằng JS -->
        </div>

        <!-- Thống kê nhỏ gọn ở chân cột trái -->
        <div class="px-4 py-2.5 border-t border-[#EAE2D4] dark:border-[#2E241F] text-[11px] text-coffeeSoft dark:text-[#8E8176] flex items-center justify-between">
          <span id="notesCountLabel">0 ghi chú</span>
          <span>Tự động lưu cục bộ</span>
        </div>
      </aside>

      <!-- CỘT PHẢI: Khung viết ghi chú -->
      <main id="editorPanel" class="hidden md:flex flex-1 flex-col h-full overflow-hidden bg-cream dark:bg-darkBg p-3 sm:p-5 lg:p-7">

        <!-- Trạng thái trống khi chưa chọn hoặc không có ghi chú -->
        <div id="emptyState" class="hidden flex-1 flex-col items-center justify-center text-center max-w-sm mx-auto">
          <div class="w-14 h-14 rounded-2xl bg-ivory dark:bg-darkCard flex items-center justify-center mb-4 text-moss dark:text-[#86A98B]">
            <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="1.6" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"/></svg>
          </div>
          <h2 class="font-heading text-lg font-bold mb-1">Chưa có ghi chú nào được chọn</h2>
          <p class="text-sm text-coffeeSoft dark:text-[#A99B8F] mb-5">Hãy chọn một trang ghi chú ở cột bên trái hoặc bắt đầu viết một ý tưởng mới.</p>
          <button onclick="createNewNote()" class="px-4 py-2 rounded-xl bg-moss text-[#FDFBF7] text-sm font-medium hover:bg-mossLight transition">
            + Viết ghi chú mới
          </button>
        </div>

        <!-- Tờ giấy viết ghi chú -->
        <div id="editorCard" class="flex-1 flex flex-col max-w-4xl w-full mx-auto rounded-2xl border border-[#E6DEC8] dark:border-[#362B24] shadow-sm overflow-hidden transition-colors duration-200 paper-cream">

          <!-- Thanh công cụ phía trên tờ giấy (gọn gàng, không rườm rà) -->
          <div class="px-5 py-3 border-b border-black/5 dark:border-white/5 flex flex-wrap items-center justify-between gap-2">
            <!-- Chọn chủ đề & màu giấy -->
            <div class="flex items-center gap-2.5 flex-wrap">
              <select id="editorTopic" class="text-xs font-medium px-2.5 py-1.5 rounded-lg bg-black/[0.04] dark:bg-white/[0.06] border border-transparent hover:border-black/10 dark:hover:border-white/10 focus:outline-none cursor-pointer">
                <option value="Học tập">Học tập</option>
                <option value="Công việc">Công việc</option>
                <option value="Cá nhân">Cá nhân</option>
                <option value="Ý tưởng">Ý tưởng</option>
              </select>

              <!-- Bảng chọn màu nhãn giấy -->
              <div class="flex items-center gap-1.5 pl-1" id="editorColorPicker" title="Màu nhãn giấy">
                <!-- Render bằng JS -->
              </div>
            </div>

            <!-- Các thao tác nhanh: Chèn ảnh, Báo thức, Ghim, Xóa -->
            <div class="flex items-center gap-1">
              <!-- Chèn ảnh -->
              <input type="file" id="imageFileInput" accept="image/*" multiple class="hidden" />
              <button id="insertImageBtn" class="p-2 rounded-xl text-coffeeSoft dark:text-[#B8ABA0] hover:bg-black/5 dark:hover:bg-white/10 transition flex items-center gap-1.5 text-xs font-medium" title="Chèn hình ảnh (hoặc Ctrl+V để dán ảnh)">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/></svg>
                <span class="hidden sm:inline">Chèn ảnh</span>
              </button>

              <!-- Đặt báo thức -->
              <div class="relative">
                <button id="alarmToggleBtn" class="p-2 rounded-xl text-coffeeSoft dark:text-[#B8ABA0] hover:bg-black/5 dark:hover:bg-white/10 transition flex items-center gap-1.5 text-xs font-medium" title="Đặt báo thức nhắc nhở">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"/></svg>
                  <span class="hidden sm:inline">Báo thức</span>
                </button>

                <!-- Popover đặt báo thức -->
                <div id="alarmPopover" class="hidden absolute right-0 mt-2 w-72 p-4 rounded-2xl bg-white dark:bg-[#2B221D] border border-[#E5DCCD] dark:border-[#3E3129] shadow-xl z-30 fade-in">
                  <div class="flex items-center justify-between mb-3">
                    <span class="font-heading text-sm font-bold">Đặt báo thức ghi chú</span>
                    <button id="closeAlarmPopover" class="text-coffeeSoft hover:text-coffee dark:text-[#A99B8F]">
                      <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                    </button>
                  </div>
                  <div class="space-y-3">
                    <div>
                      <label class="block text-[11px] font-medium text-coffeeSoft dark:text-[#A99B8F] mb-1">Ngày &amp; Giờ nhắc</label>
                      <input id="alarmDatetimeInput" type="datetime-local" class="w-full px-3 py-2 text-xs rounded-xl bg-ivory/70 dark:bg-darkBg border border-[#E5DCCD] dark:border-[#3E3129] focus:outline-none focus:ring-2 focus:ring-moss/30" />
                    </div>
                    <div class="flex items-center gap-2 pt-1">
                      <button id="saveAlarmBtn" class="flex-1 py-2 rounded-xl bg-moss text-[#FDFBF7] text-xs font-medium hover:bg-mossLight transition">Lưu báo thức</button>
                      <button id="clearAlarmBtn" class="px-3 py-2 rounded-xl border border-[#E5DCCD] dark:border-[#3E3129] text-xs hover:bg-black/5 dark:hover:bg-white/5 transition">Tắt</button>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Ghim / Đánh dấu sao -->
              <button id="pinNoteBtn" class="p-2 rounded-xl text-coffeeSoft dark:text-[#B8ABA0] hover:bg-black/5 dark:hover:bg-white/10 transition" title="Ghim / Đánh dấu sao lên đầu">
                <svg id="pinStarIcon" class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.197-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.784-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z"/></svg>
              </button>

              <!-- Xóa ghi chú -->
              <button id="deleteNoteBtn" class="p-2 rounded-xl text-coffeeSoft dark:text-[#B8ABA0] hover:text-red-700 dark:hover:text-red-400 hover:bg-red-50 dark:hover:bg-red-900/20 transition" title="Xóa ghi chú này">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
              </button>
            </div>
          </div>

          <!-- Vùng soạn thảo cuộn mượt -->
          <div class="flex-1 overflow-y-auto px-5 sm:px-8 py-5 flex flex-col">
            <!-- Tiêu đề -->
            <input
              id="editorTitle"
              type="text"
              placeholder="Tiêu đề ghi chú..."
              class="font-heading text-xl sm:text-2xl font-bold bg-transparent border-none focus:outline-none placeholder:text-coffeeSoft/40 dark:placeholder:text-[#82756B]/50 w-full mb-2.5"
            />

            <!-- Thông tin cập nhật, thẻ tag và báo thức -->
            <div class="flex flex-wrap items-center gap-x-4 gap-y-2 text-xs text-coffeeSoft dark:text-[#A99B8F] pb-4 mb-4 border-b border-black/5 dark:border-white/5">
              <span id="saveStatus" class="flex items-center gap-1.5">
                <span class="w-1.5 h-1.5 rounded-full bg-moss dark:bg-[#7CA082]"></span>
                <span id="updatedAtText">Vừa tạo</span>
              </span>

              <!-- Nhãn thẻ tag -->
              <div class="flex items-center gap-1.5 flex-wrap flex-1 min-w-[180px]">
                <svg class="w-3.5 h-3.5 opacity-60 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M7 7h.01M7 3h5c.512 0 1.024.195 1.414.586l7 7a2 2 0 010 2.828l-7 7a2 2 0 01-2.828 0l-7-7A1.994 1.994 0 013 12V7a4 4 0 014-4z"/></svg>
                <input
                  id="editorTags"
                  type="text"
                  placeholder="Thêm thẻ (vd: #đọc-sách, #kế-hoạch)..."
                  class="bg-transparent focus:outline-none text-xs flex-1 placeholder:text-coffeeSoft/50 dark:placeholder:text-[#82756B]"
                />
              </div>

              <!-- Huy hiệu báo thức đang cài (nếu có) -->
              <div id="alarmBadgeContainer" class="hidden">
                <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-amber-100/90 text-amber-900 dark:bg-amber-900/40 dark:text-amber-200 text-[11px] font-medium">
                  <svg class="w-3 h-3" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                  <span id="alarmBadgeText"></span>
                </span>
              </div>
            </div>

            <!-- Nội dung ghi chú -->
            <textarea
              id="editorContent"
              placeholder="Viết suy nghĩ, kế hoạch hoặc dán hình ảnh (Ctrl+V) vào đây..."
              class="w-full flex-1 min-h-[240px] bg-transparent resize-none focus:outline-none text-[15px] leading-relaxed placeholder:text-coffeeSoft/45 dark:placeholder:text-[#82756B]/60"
            ></textarea>

            <!-- Bộ sưu tập hình ảnh đính kèm trong ghi chú -->
            <div id="noteImagesContainer" class="hidden mt-5 pt-4 border-t border-black/5 dark:border-white/5">
              <div class="text-xs font-medium text-coffeeSoft dark:text-[#A99B8F] mb-2.5 flex items-center justify-between">
                <span>Hình ảnh đính kèm</span>
                <span class="text-[11px] opacity-75">Nhấn vào ảnh để xem rõ</span>
              </div>
              <div id="noteImagesGrid" class="grid grid-cols-2 sm:grid-cols-3 gap-3">
                <!-- Render bằng JS -->
              </div>
            </div>
          </div>

          <!-- Chân trang tối giản -->
          <div class="px-5 py-2 border-t border-black/5 dark:border-white/5 text-[11px] text-coffeeSoft/80 dark:text-[#96897E] flex items-center justify-between">
            <span id="wordCountText">0 từ</span>
            <span>Mẹo: Có thể dán ảnh trực tiếp bằng Ctrl + V</span>
          </div>
        </div>
      </main>
    </div>
  </div>

  <!-- MODAL: TỜ LỊCH VIỆT NAM & NGÀY NGHỈ LỄ -->
  <div id="calendarModal" class="hidden fixed inset-0 z-50 bg-black/45 backdrop-blur-[2px] flex items-center justify-center p-3 sm:p-5">
    <div class="bg-cream dark:bg-[#1E1714] border border-[#E5DCCD] dark:border-[#3A2E27] rounded-2xl shadow-2xl w-full max-w-5xl max-h-[92vh] flex flex-col overflow-hidden fade-in">

      <!-- Header Modal Lịch -->
      <div class="px-5 py-4 border-b border-[#EAE2D4] dark:border-[#322721] flex flex-wrap items-center justify-between gap-3 bg-[#F7F3EB] dark:bg-[#251D19]">
        <div>
          <h2 class="font-heading text-lg font-bold flex items-center gap-2">
            <span>Tờ Lịch Việt Nam &amp; Dịp Nghỉ Lễ</span>
          </h2>
          <p id="nextHolidayCountdown" class="text-xs text-moss dark:text-[#8FB495] font-medium mt-0.5"></p>
        </div>
        <div class="flex items-center gap-2">
          <button id="calTodayBtn" class="px-3 py-1.5 rounded-xl text-xs font-medium border border-[#DED4C3] dark:border-[#3E3129] hover:bg-white dark:hover:bg-darkCard transition">
            Hôm nay
          </button>
          <button id="closeCalendarBtn" class="p-1.5 rounded-xl hover:bg-black/5 dark:hover:bg-white/10 text-coffeeSoft dark:text-[#B8ABA0]" title="Đóng">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
          </button>
        </div>
      </div>

      <!-- Thân Modal Lịch: Trái (Tờ lịch tháng) + Phải (Danh sách ngày nghỉ lễ VN) -->
      <div class="flex-1 overflow-y-auto grid grid-cols-1 lg:grid-cols-12">

        <!-- Tờ lịch tháng -->
        <div class="lg:col-span-7 p-4 sm:p-5 border-b lg:border-b-0 lg:border-r border-[#EAE2D4] dark:border-[#322721]">
          <div class="flex items-center justify-between mb-4">
            <button id="calPrevMonth" class="p-2 rounded-xl hover:bg-ivory dark:hover:bg-darkCard transition" title="Tháng trước">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
            </button>
            <div class="text-center">
              <h3 id="calMonthTitle" class="font-heading text-base sm:text-lg font-bold"></h3>
              <p id="calLunarMonthTitle" class="text-[11px] text-coffeeSoft dark:text-[#A99B8F]"></p>
            </div>
            <button id="calNextMonth" class="p-2 rounded-xl hover:bg-ivory dark:hover:bg-darkCard transition" title="Tháng sau">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
            </button>
          </div>

          <!-- Thứ trong tuần -->
          <div class="grid grid-cols-7 text-center text-[11px] font-semibold text-coffeeSoft dark:text-[#A99B8F] mb-2">
            <div>T2</div><div>T3</div><div>T4</div><div>T5</div><div>T6</div>
            <div class="text-amber-700 dark:text-amber-400">T7</div>
            <div class="text-red-700 dark:text-red-400">CN</div>
          </div>

          <!-- Lưới ngày -->
          <div id="calGrid" class="grid grid-cols-7 gap-1.5">
            <!-- Render bằng JS -->
          </div>

          <!-- Chi tiết ngày đang chọn -->
          <div id="selectedDateInfo" class="mt-4 p-3.5 rounded-xl bg-ivory/80 dark:bg-darkCard border border-[#E8E0D2] dark:border-[#362B24] flex flex-wrap items-center justify-between gap-3">
            <div>
              <div id="selSolarText" class="text-sm font-bold"></div>
              <div id="selLunarText" class="text-xs text-coffeeSoft dark:text-[#A99B8F]"></div>
              <div id="selHolidayText" class="text-xs font-medium text-red-700 dark:text-red-400 mt-0.5 hidden"></div>
            </div>
            <button id="createNoteForDateBtn" class="px-3 py-1.5 rounded-xl bg-moss text-[#FDFBF7] text-xs font-medium hover:bg-mossLight transition">
              + Ghi chú ngày này
            </button>
          </div>
        </div>

        <!-- Cột Phải: Danh sách các dịp nghỉ lễ Việt Nam -->
        <div class="lg:col-span-5 p-4 sm:p-5 bg-[#FAF6EE]/60 dark:bg-[#191310]/60 flex flex-col">
          <div class="flex items-center justify-between mb-3">
            <h3 class="font-heading text-sm font-bold">Các dịp nghỉ lễ Việt Nam</h3>
            <div class="flex rounded-lg border border-[#DED4C3] dark:border-[#3A2E27] overflow-hidden text-xs">
              <button data-hol-year="2026" class="hol-year-btn px-2.5 py-1 font-medium transition">2026</button>
              <button data-hol-year="2027" class="hol-year-btn px-2.5 py-1 font-medium transition">2027</button>
            </div>
          </div>
          <p class="text-[11px] text-coffeeSoft dark:text-[#A99B8F] mb-3">
            Nhấn vào từng dịp lễ để xem nhanh trên tờ lịch tháng.
          </p>
          <div id="holidayListContainer" class="space-y-2 overflow-y-auto max-h-[380px] pr-1">
            <!-- Render bằng JS -->
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL: XEM ẢNH PHÓNG TO -->
  <div id="imageLightbox" class="hidden fixed inset-0 z-[60] bg-black/80 backdrop-blur-sm flex items-center justify-center p-4" onclick="this.classList.add('hidden')">
    <img id="lightboxImg" src="" alt="Xem ảnh" class="max-w-full max-h-[90vh] rounded-xl shadow-2xl object-contain" />
  </div>

  <!-- MODAL: BÁO THỨC ĐANG REO -->
  <div id="alarmRingModal" class="hidden fixed inset-0 z-[70] bg-black/50 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-cream dark:bg-darkCard border border-[#E5DCCD] dark:border-[#3E3129] rounded-2xl shadow-2xl max-w-sm w-full p-6 text-center fade-in">
      <div class="w-14 h-14 mx-auto rounded-full bg-amber-100 dark:bg-amber-900/40 text-amber-700 dark:text-amber-300 flex items-center justify-center mb-4 animate-bounce">
        <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"/></svg>
      </div>
      <p class="text-xs uppercase tracking-wider font-semibold text-amber-700 dark:text-amber-400 mb-1">Đến giờ nhắc nhở</p>
      <h3 id="ringNoteTitle" class="font-heading text-lg font-bold mb-2"></h3>
      <p id="ringNoteSnippet" class="text-xs text-coffeeSoft dark:text-[#A99B8F] mb-5 line-clamp-2"></p>
      <div class="flex flex-col gap-2">
        <button id="ringOpenNoteBtn" class="w-full py-2.5 rounded-xl bg-moss text-[#FDFBF7] text-sm font-medium hover:bg-mossLight transition">Mở ghi chú ngay</button>
        <div class="flex gap-2">
          <button id="ringSnoozeBtn" class="flex-1 py-2 rounded-xl border border-[#DED4C3] dark:border-[#3E3129] text-xs font-medium hover:bg-black/5 dark:hover:bg-white/5 transition">Báo lại sau 5 phút</button>
          <button id="ringDismissBtn" class="flex-1 py-2 rounded-xl bg-ivory dark:bg-darkBg text-xs font-medium hover:opacity-80 transition">Tắt báo thức</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    /*************************************************************************
     * 1. CẤU HÌNH MÀU SẮC, CHỦ ĐỀ & DỮ LIỆU MẪU
     *************************************************************************/
    const STORAGE_KEY = 'so_ghi_chu_ca_nhan_v1';
    const THEME_KEY = 'so_ghi_chu_theme_v1';

    const PAPER_COLORS = [
      { id: 'cream', name: 'Giấy kem', dot: '#FAF6EE', border: '#DDD2BE' },
      { id: 'moss', name: 'Xanh rêu nhạt', dot: '#E2ECE3', border: '#AFC4B2' },
      { id: 'amber', name: 'Vàng hổ phách', dot: '#F7EBD0', border: '#DEC38E' },
      { id: 'rose', name: 'Hồng đất', dot: '#F3DFDA', border: '#D9B1A8' },
      { id: 'mist', name: 'Xám sương', dot: '#E5E9EE', border: '#B9C2CD' },
    ];

    const TOPICS = ['Tất cả', 'Học tập', 'Công việc', 'Cá nhân', 'Ý tưởng'];

    const SAMPLE_NOTES = [
      {
        id: 'sample-1',
        title: 'Kế hoạch đọc sách & ghi chép cuối năm',
        topic: 'Cá nhân',
        color: 'cream',
        tags: '#đọc-sách, #tổng-kết',
        pinned: true,
        content:
          'Mục tiêu tháng 12 trước khi bước sang năm mới:\n\n' +
          '1. Đọc xong cuốn "Một đời như kẻ tìm đường" — ghi lại 5 trích dẫn tâm đắc nhất.\n' +
          '2. Sắp xếp lại tủ sách cá nhân theo nhóm: Văn học, Tư duy, Lịch sử.\n' +
          '3. Dành 20 phút mỗi tối viết nhật ký biết ơn để giữ tâm trí nhẹ nhàng.\n\n' +
          'Ghi chú nhỏ: Mở Tờ lịch Việt Nam ở góc trên để lên lịch về quê dịp Tết Dương lịch và Tết Nguyên Đán sớm.',
        images: [],
        alarmTime: null,
        alarmFired: false,
        updatedAt: Date.now() - 1000 * 60 * 25,
      },
      {
        id: 'sample-2',
        title: 'Lịch nghỉ Tết Đinh Mùi 2027 & chuẩn bị về quê',
        topic: 'Cá nhân',
        color: 'amber',
        tags: '#tết-2027, #gia-đình',
        pinned: true,
        content:
          'Theo lịch nghỉ lễ Việt Nam năm 2027:\n' +
          '• Tết Dương lịch: Nghỉ từ Thứ Sáu 01/01 đến Chủ nhật 03/01/2027.\n' +
          '• Tết Nguyên Đán Đinh Mùi: Mùng 1 Tết rơi vào Thứ Bảy 06/02/2027 (nghỉ chính thức từ 04/02 – 10/02/2027).\n\n' +
          'Việc cần chuẩn bị sớm:\n' +
          '- Đặt vé tàu/xe trước 4 tuần.\n' +
          '- Danh sách quà biếu ông bà hai bên.\n' +
          '- Tổng dọn góc làm việc trước ngày 28 tháng Chạp.',
        images: [],
        alarmTime: null,
        alarmFired: false,
        updatedAt: Date.now() - 1000 * 60 * 60 * 3,
      },
      {
        id: 'sample-3',
        title: 'Tóm tắt phương pháp ghi chú Zettelkasten',
        topic: 'Học tập',
        color: 'moss',
        tags: '#zettelkasten, #phương-pháp',
        pinned: false,
        content:
          'Nguyên tắc cốt lõi khi xây dựng thư viện ghi chú cá nhân:\n\n' +
          '• Ghi chú nguyên tử (Atomic Notes): Mỗi ghi chú chỉ xoay quanh một ý tưởng rõ ràng, trọn vẹn.\n' +
          '• Diễn đạt bằng ngôn ngữ của mình: Tránh chép nguyên văn từ sách, hãy viết lại như đang giải thích cho một người bạn.\n' +
          '• Liên kết bằng từ khóa (#thẻ): Gắn nhãn chủ đề để dễ dàng tìm lại khi cần kết nối ý tưởng mới.',
        images: [],
        alarmTime: null,
        alarmFired: false,
        updatedAt: Date.now() - 1000 * 60 * 60 * 22,
      },
      {
        id: 'sample-4',
        title: 'Checklist bàn giao công việc trước kỳ nghỉ lễ',
        topic: 'Công việc',
        color: 'mist',
        tags: '#dự-án, #checklist',
        pinned: false,
        content:
          'Các đầu việc cần hoàn tất trong tuần:\n' +
          '☑ Cập nhật tiến độ tài liệu hướng dẫn người dùng.\n' +
          '☑ Gửi báo cáo tổng kết quý IV cho trưởng nhóm.\n' +
          '☐ Kiểm tra lại lịch trực và thông báo nghỉ lễ cho đối tác.\n' +
          '☐ Sao lưu dữ liệu quan trọng lên thư mục lưu trữ chung.',
        images: [],
        alarmTime: null,
        alarmFired: false,
        updatedAt: Date.now() - 1000 * 60 * 60 * 48,
      },
      {
        id: 'sample-5',
        title: 'Ý tưởng góc đọc sách tối giản phong cách thư viện gỗ',
        topic: 'Ý tưởng',
        color: 'rose',
        tags: '#không-gian, #cảm-hứng',
        pinned: false,
        content:
          'Phác thảo không gian làm việc yên tĩnh:\n' +
          '- Ánh sáng vàng ấm 3000K từ đèn bàn chụp vải.\n' +
          '- Bảng màu chủ đạo: gỗ nâu cà phê, giấy kem ngà và một chậu dương xỉ xanh rêu.\n' +
          '- Một tờ lịch bàn nhỏ để theo dõi ngày âm/dương và các ngày lễ sum họp.\n\n' +
          'Gợi ý: Bạn có thể nhấn nút "Chèn ảnh" hoặc Ctrl+V để lưu ảnh tham khảo ngay tại đây.',
        images: [],
        alarmTime: null,
        alarmFired: false,
        updatedAt: Date.now() - 1000 * 60 * 60 * 75,
      },
    ];

    /*************************************************************************
     * 2. LỊCH ÂM DƯƠNG VIỆT NAM (Thuật toán Hồ Ngọc Đức) & NGÀY NGHỈ LỄ VN
     *************************************************************************/
    function INT(d) { return Math.floor(d); }
    function jdFromDate(dd, mm, yy) {
      const a = INT((14 - mm) / 12);
      const y = yy + 4800 - a;
      const m = mm + 12 * a - 3;
      let jd = dd + INT((153 * m + 2) / 5) + 365 * y + INT(y / 4) - INT(y / 100) + INT(y / 400) - 32045;
      if (jd < 2299161) {
        jd = dd + INT((153 * m + 2) / 5) + 365 * y + INT(y / 4) - 32083;
      }
      return jd;
    }
    function getNewMoonDay(k, timeZone) {
      const T = k / 1236.85;
      const T2 = T * T;
      const T3 = T2 * T;
      const dr = Math.PI / 180;
      let Jd1 = 2415020.75933 + 29.53058868 * k + 0.0001178 * T2 - 0.000000155 * T3;
      Jd1 = Jd1 + 0.00033 * Math.sin((166.56 + 132.87 * T - 0.009173 * T2) * dr);
      const M = 359.2242 + 29.10535608 * k - 0.0000333 * T2 - 0.00000347 * T3;
      const Mpr = 306.0253 + 385.81691806 * k + 0.0107306 * T2 + 0.00001236 * T3;
      const F = 21.2964 + 390.67050646 * k - 0.0016528 * T2 - 0.00000239 * T3;
      let C1 = (0.1734 - 0.000393 * T) * Math.sin(M * dr) + 0.0021 * Math.sin(2 * dr * M);
      C1 = C1 - 0.4068 * Math.sin(Mpr * dr) + 0.0161 * Math.sin(dr * 2 * Mpr);
      C1 = C1 - 0.0004 * Math.sin(dr * 3 * Mpr);
      C1 = C1 + 0.0104 * Math.sin(dr * 2 * F) - 0.0051 * Math.sin(dr * (M + Mpr));
      C1 = C1 - 0.0074 * Math.sin(dr * (M - Mpr)) + 0.0004 * Math.sin(dr * (2 * F + M));
      C1 = C1 - 0.0004 * Math.sin(dr * (2 * F - M)) - 0.0006 * Math.sin(dr * (2 * F + Mpr));
      C1 = C1 + 0.0010 * Math.sin(dr * (2 * F - Mpr)) + 0.0005 * Math.sin(dr * (2 * Mpr + M));
      const deltat = T < -11
        ? 0.001 + 0.000839 * T + 0.0002261 * T2 - 0.00000845 * T3 - 0.000000081 * T * T3
        : -0.000278 + 0.000265 * T + 0.000262 * T2;
      return INT(Jd1 + C1 - deltat + 0.5 + timeZone / 24);
    }
    function getSunLongitude(jdn, timeZone) {
      const T = (jdn - 2451545.5 - timeZone / 24) / 36525;
      const T2 = T * T;
      const dr = Math.PI / 180;
      const M = 357.52910 + 35999.05030 * T - 0.0001559 * T2 - 0.00000048 * T * T2;
      const L0 = 280.46645 + 36000.76983 * T + 0.0003032 * T2;
      let DL = (1.914600 - 0.004817 * T - 0.000014 * T2) * Math.sin(dr * M);
      DL = DL + (0.019993 - 0.000101 * T) * Math.sin(dr * 2 * M) + 0.000290 * Math.sin(dr * 3 * M);
      let L = (L0 + DL) * dr;
      L = L - Math.PI * 2 * INT(L / (Math.PI * 2));
      return INT((L / Math.PI) * 6);
    }
    function getLunarMonth11(yy, timeZone) {
      const off = jdFromDate(31, 12, yy) - 2415021;
      const k = INT(off / 29.530588853);
      let nm = getNewMoonDay(k, timeZone);
      if (getSunLongitude(nm, timeZone) >= 9) nm = getNewMoonDay(k - 1, timeZone);
      return nm;
    }
    function getLeapMonthOffset(a11, timeZone) {
      const k = INT((a11 - 2415021.076998695) / 29.530588853 + 0.5);
      let last = 0, i = 1;
      let arc = getSunLongitude(getNewMoonDay(k + i, timeZone), timeZone);
      do {
        last = arc;
        i++;
        arc = getSunLongitude(getNewMoonDay(k + i, timeZone), timeZone);
      } while (arc !== last && i < 14);
      return i - 1;
    }
    function convertSolar2Lunar(dd, mm, yy) {
      const timeZone = 7;
      const dayNumber = jdFromDate(dd, mm, yy);
      const k = INT((dayNumber - 2415021.076998695) / 29.530588853);
      let monthStart = getNewMoonDay(k + 1, timeZone);
      if (monthStart > dayNumber) monthStart = getNewMoonDay(k, timeZone);
      let a11 = getLunarMonth11(yy, timeZone);
      let b11 = a11;
      let lunarYear;
      if (a11 >= monthStart) {
        lunarYear = yy;
        a11 = getLunarMonth11(yy - 1, timeZone);
      } else {
        lunarYear = yy + 1;
        b11 = getLunarMonth11(yy + 1, timeZone);
      }
      const lunarDay = dayNumber - monthStart + 1;
      const diff = INT((monthStart - a11) / 29);
      let lunarLeap = 0;
      let lunarMonth = diff + 11;
      if (b11 - a11 > 365) {
        const leapMonthDiff = getLeapMonthOffset(a11, timeZone);
        if (diff >= leapMonthDiff) {
          lunarMonth = diff + 10;
          if (diff === leapMonthDiff) lunarLeap = 1;
        }
      }
      if (lunarMonth > 12) lunarMonth -= 12;
      if (lunarMonth >= 11 && diff < 4) lunarYear -= 1;
      return { day: lunarDay, month: lunarMonth, year: lunarYear, leap: lunarLeap };
    }

    // Dữ liệu các dịp nghỉ lễ Việt Nam (2026 & 2027 chính xác)
    const VN_HOLIDAYS = {
      2026: [
        {
          name: 'Tết Dương lịch 2026',
          start: '2026-01-01',
          end: '2026-01-01',
          dates: ['2026-01-01'],
          desc: 'Nghỉ 01 ngày Thứ Năm (01/01/2026)',
        },
        {
          name: 'Tết Nguyên Đán Bính Ngọ 2026',
          start: '2026-02-14',
          end: '2026-02-22',
          dates: [
            '2026-02-14','2026-02-15','2026-02-16','2026-02-17','2026-02-18',
            '2026-02-19','2026-02-20','2026-02-21','2026-02-22'
          ],
          desc: '27 tháng Chạp – Mùng 6 Tết (9 ngày liên tục khu vực công; Mùng 1: 17/02/2026)',
        },
        {
          name: 'Giỗ Tổ Hùng Vương (10/3 Âm lịch)',
          start: '2026-04-26',
          end: '2026-04-27',
          dates: ['2026-04-26', '2026-04-27'],
          desc: 'Chủ Nhật 26/04/2026 — Nghỉ bù Thứ Hai 27/04/2026',
        },
        {
          name: 'Ngày Giải phóng miền Nam & Quốc tế Lao động',
          start: '2026-04-30',
          end: '2026-05-03',
          dates: ['2026-04-30', '2026-05-01', '2026-05-02', '2026-05-03'],
          desc: 'Nghỉ liên tiếp 4 ngày (30/04 – 03/05/2026 gồm cuối tuần)',
        },
        {
          name: 'Lễ Quốc khánh 2/9',
          start: '2026-08-29',
          end: '2026-09-02',
          dates: ['2026-08-29', '2026-08-30', '2026-08-31', '2026-09-01', '2026-09-02'],
          desc: 'Kỳ nghỉ lễ Quốc khánh (chính lễ 02/09/2026)',
        },
        {
          name: 'Ngày Văn hóa Việt Nam',
          start: '2026-11-24',
          end: '2026-11-24',
          dates: ['2026-11-24'],
          desc: 'Thứ Ba 24/11/2026 — Nghỉ 01 ngày hưởng nguyên lương',
        },
      ],
      2027: [
        {
          name: 'Tết Dương lịch 2027',
          start: '2027-01-01',
          end: '2027-01-03',
          dates: ['2027-01-01', '2027-01-02', '2027-01-03'],
          desc: 'Nghỉ 3 ngày liên tục (Thứ Sáu 01/01 – Chủ Nhật 03/01/2027)',
        },
        {
          name: 'Tết Nguyên Đán Đinh Mùi 2027',
          start: '2027-02-04',
          end: '2027-02-10',
          dates: [
            '2027-02-04','2027-02-05','2027-02-06','2027-02-07',
            '2027-02-08','2027-02-09','2027-02-10'
          ],
          desc: '28 tháng Chạp – Mùng 5 Tết (7 ngày liên tục; Mùng 1 Tết: Thứ Bảy 06/02/2027)',
        },
        {
          name: 'Giỗ Tổ Hùng Vương (10/3 Âm lịch)',
          start: '2027-04-16',
          end: '2027-04-18',
          dates: ['2027-04-16', '2027-04-17', '2027-04-18'],
          desc: 'Nghỉ 3 ngày liên tục (Thứ Sáu 16/04 – Chủ Nhật 18/04/2027)',
        },
        {
          name: 'Ngày Chiến thắng 30/4 & Quốc tế Lao động 1/5',
          start: '2027-04-30',
          end: '2027-05-03',
          dates: ['2027-04-30', '2027-05-01', '2027-05-02', '2027-05-03'],
          desc: 'Nghỉ 4 ngày liên tục (Thứ Sáu 30/04 – Thứ Hai 03/05/2027)',
        },
        {
          name: 'Ngày Tổ quốc tri ân – Thương binh, Liệt sĩ',
          start: '2027-07-27',
          end: '2027-07-27',
          dates: ['2027-07-27'],
          desc: 'Thứ Ba 27/07/2027 — Nghỉ 01 ngày hưởng nguyên lương',
        },
        {
          name: 'Lễ Quốc khánh 2/9',
          start: '2027-09-02',
          end: '2027-09-05',
          dates: ['2027-09-02', '2027-09-03', '2027-09-04', '2027-09-05'],
          desc: 'Nghỉ 4 ngày liên tục (Thứ Năm 02/09 – Chủ Nhật 05/09/2027)',
        },
        {
          name: 'Ngày Văn hóa Việt Nam',
          start: '2027-11-24',
          end: '2027-11-24',
          dates: ['2027-11-24'],
          desc: 'Thứ Tư 24/11/2027 — Nghỉ 01 ngày hưởng nguyên lương',
        },
      ],
    };

    function getHolidayInfoForDate(isoDate) {
      const y = Number(isoDate.slice(0, 4));
      const list = VN_HOLIDAYS[y] || [];
      for (const h of list) {
        if (h.dates.includes(isoDate)) return h;
      }
      // Fallback ngày lễ cố định cho các năm khác
      const md = isoDate.slice(5);
      if (md === '01-01') return { name: 'Tết Dương lịch', desc: 'Nghỉ lễ 1/1' };
      if (md === '04-30') return { name: 'Ngày Giải phóng miền Nam', desc: 'Nghỉ lễ 30/4' };
      if (md === '05-01') return { name: 'Quốc tế Lao động', desc: 'Nghỉ lễ 1/5' };
      if (md === '07-27' && y >= 2027) return { name: 'Ngày Tổ quốc tri ân - Thương binh, Liệt sĩ', desc: 'Nghỉ lễ 27/7' };
      if (md === '09-02') return { name: 'Quốc khánh 2/9', desc: 'Nghỉ lễ Quốc khánh' };
      if (md === '11-24' && y >= 2026) return { name: 'Ngày Văn hóa Việt Nam', desc: 'Nghỉ lễ 24/11' };
      return null;
    }

    /*************************************************************************
     * 3. TRẠNG THÁI ỨNG DỤNG
     *************************************************************************/
    let notes = [];
    let activeNoteId = null;
    let searchQuery = '';
    let selectedTopicFilter = 'Tất cả';
    let selectedColorFilter = 'all';
    let filterPinnedOnly = false;
    let saveTimer = null;
    let ringingNoteId = null;
    let ringSoundInterval = null;

    // Trạng thái tờ lịch
    const today = new Date();
    let calViewYear = today.getFullYear();
    let calViewMonth = today.getMonth(); // 0-11
    let calSelectedIso = toIsoDate(today);
    let holListYear = VN_HOLIDAYS[today.getFullYear()] ? today.getFullYear() : 2027;

    function toIsoDate(d) {
      const y = d.getFullYear();
      const m = String(d.getMonth() + 1).padStart(2, '0');
      const day = String(d.getDate()).padStart(2, '0');
      return `${y}-${m}-${day}`;
    }

    /*************************************************************************
     * 4. LƯU TRỮ LOCALSTORAGE & KHỞI TẠO
     *************************************************************************/
    function loadNotes() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed) && parsed.length > 0) {
            notes = parsed;
            return;
          }
        }
      } catch (e) {
        console.warn('Không đọc được localStorage:', e);
      }
      notes = JSON.parse(JSON.stringify(SAMPLE_NOTES));
      persistNotes();
    }

    function persistNotes() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(notes));
      } catch (e) {
        alert('Bộ nhớ trình duyệt gần đầy (do chứa nhiều ảnh lớn). Hãy xóa bớt ảnh cũ để tiếp tục lưu.');
      }
    }

    function initTheme() {
      const saved = localStorage.getItem(THEME_KEY);
      if (saved === 'dark') {
        document.documentElement.classList.add('dark');
      } else {
        document.documentElement.classList.remove('dark');
      }
    }

    function toggleTheme() {
      const isDark = document.documentElement.classList.toggle('dark');
      localStorage.setItem(THEME_KEY, isDark ? 'dark' : 'light');
    }

    /*************************************************************************
     * 5. ĐỊNH DẠNG THỜI GIAN & TIỆN ÍCH
     *************************************************************************/
    function formatUpdatedAt(ts) {
      const d = new Date(ts);
      const hh = String(d.getHours()).padStart(2, '0');
      const mm = String(d.getMinutes()).padStart(2, '0');
      const ss = String(d.getSeconds()).padStart(2, '0');
      const dd = String(d.getDate()).padStart(2, '0');
      const mo = String(d.getMonth() + 1).padStart(2, '0');
      const yy = d.getFullYear();
      return `${hh}:${mm}:${ss} • ${dd}/${mo}/${yy}`;
    }

    function formatShortTime(ts) {
      const d = new Date(ts);
      const now = new Date();
      const sameDay =
        d.getDate() === now.getDate() &&
        d.getMonth() === now.getMonth() &&
        d.getFullYear() === now.getFullYear();
      const hh = String(d.getHours()).padStart(2, '0');
      const mm = String(d.getMinutes()).padStart(2, '0');
      if (sameDay) return `${hh}:${mm}`;
      return `${String(d.getDate()).padStart(2, '0')}/${String(d.getMonth() + 1).padStart(2, '0')}`;
    }

    function formatAlarmLabel(isoStr) {
      if (!isoStr) return '';
      const d = new Date(isoStr);
      if (isNaN(d.getTime())) return '';
      const hh = String(d.getHours()).padStart(2, '0');
      const mm = String(d.getMinutes()).padStart(2, '0');
      const dd = String(d.getDate()).padStart(2, '0');
      const mo = String(d.getMonth() + 1).padStart(2, '0');
      return `${hh}:${mm} (${dd}/${mo})`;
    }

    function getActiveNote() {
      return notes.find((n) => n.id === activeNoteId) || null;
    }

    function countWords(text) {
      const trimmed = (text || '').trim();
      if (!trimmed) return 0;
      return trimmed.split(/\s+/).length;
    }

    /*************************************************************************
     * 6. RENDER BỘ LỌC & DANH SÁCH GHI CHÚ BÊN TRÁI
     *************************************************************************/
    function renderFilters() {
      // Lọc theo chủ đề
      const topicWrap = document.getElementById('topicFilters');
      topicWrap.innerHTML = TOPICS.map((t) => {
        const active = selectedTopicFilter === t;
        return `
          <button
            onclick="setTopicFilter('${t}')"
            class="px-2.5 py-1 rounded-lg text-[11px] font-medium transition ${
              active
                ? 'bg-moss text-[#FDFBF7] dark:bg-[#49634D]'
                : 'bg-white/70 dark:bg-darkCard text-coffeeSoft dark:text-[#B8ABA0] hover:bg-white dark:hover:bg-[#312620]'
            }"
          >${t}</button>
        `;
      }).join('');

      // Lọc theo màu giấy
      const colorWrap = document.getElementById('colorFilters');
      const allActive = selectedColorFilter === 'all';
      let html = `
        <button
          onclick="setColorFilter('all')"
          class="text-[11px] px-2 py-0.5 rounded-md font-medium transition ${
            allActive
              ? 'bg-coffee/10 dark:bg-white/15 text-coffee dark:text-[#F2EBE1]'
              : 'text-coffeeSoft dark:text-[#8E8176] hover:text-coffee'
          }"
        >Mọi màu</button>
      `;
      html += PAPER_COLORS.map((c) => {
        const active = selectedColorFilter === c.id;
        return `
          <button
            onclick="setColorFilter('${c.id}')"
            title="Lọc màu: ${c.name}"
            style="background-color: ${c.dot}; border-color: ${active ? '#2D3A2F' : c.border}"
            class="w-4 h-4 rounded-full border-2 transition transform ${active ? 'scale-110 ring-2 ring-moss/30 dark:ring-[#7CA082]' : 'hover:scale-105'}"
          ></button>
        `;
      }).join('');
      colorWrap.innerHTML = html;

      // Nút lọc ghim
      const pinBtn = document.getElementById('pinFilterBtn');
      if (filterPinnedOnly) {
        pinBtn.classList.add('bg-amber-100/80', 'text-amber-900', 'border-amber-300/60', 'dark:bg-amber-900/30', 'dark:text-amber-200');
      } else {
        pinBtn.classList.remove('bg-amber-100/80', 'text-amber-900', 'border-amber-300/60', 'dark:bg-amber-900/30', 'dark:text-amber-200');
      }
    }

    function getFilteredNotes() {
      const q = searchQuery.trim().toLowerCase();
      return notes
        .filter((n) => {
          if (selectedTopicFilter !== 'Tất cả' && n.topic !== selectedTopicFilter) return false;
          if (selectedColorFilter !== 'all' && n.color !== selectedColorFilter) return false;
          if (filterPinnedOnly && !n.pinned) return false;
          if (q) {
            const hay = `${n.title} ${n.content} ${n.tags} ${n.topic}`.toLowerCase();
            if (!hay.includes(q)) return false;
          }
          return true;
        })
        .sort((a, b) => {
          if (a.pinned !== b.pinned) return a.pinned ? -1 : 1;
          return b.updatedAt - a.updatedAt;
        });
    }

    function renderNotesList() {
      const listEl = document.getElementById('notesList');
      const filtered = getFilteredNotes();
      document.getElementById('notesCountLabel').textContent = `${filtered.length} / ${notes.length} ghi chú`;

      if (filtered.length === 0) {
        listEl.innerHTML = `
          <div class="text-center py-10 px-4 text-xs text-coffeeSoft dark:text-[#96897E]">
            Không tìm thấy ghi chú phù hợp.<br/>Thử đổi từ khóa hoặc bộ lọc nhé.
          </div>
        `;
        return;
      }

      listEl.innerHTML = filtered
        .map((n) => {
          const isSelected = n.id === activeNoteId;
          const colorMeta = PAPER_COLORS.find((c) => c.id === n.color) || PAPER_COLORS[0];
          const snippet = (n.content || '').replace(/\s+/g, ' ').trim() || 'Chưa có nội dung...';
          const hasImg = n.images && n.images.length > 0;
          const hasAlarm = n.alarmTime && !n.alarmFired;

          return `
            <div
              onclick="selectNote('${n.id}')"
              class="group cursor-pointer rounded-xl p-3 border transition relative ${
                isSelected
                  ? 'bg-white dark:bg-darkCard border-moss/50 dark:border-[#6B8F71] shadow-sm'
                  : 'bg-white/60 dark:bg-darkCard/50 border-transparent hover:bg-white dark:hover:bg-darkCard hover:border-[#E5DCCD] dark:hover:border-[#3A2E27]'
              }"
            >
              <div class="flex items-start justify-between gap-2 mb-1">
                <div class="flex items-center gap-2 min-w-0">
                  <span style="background-color:${colorMeta.dot}; border-color:${colorMeta.border}" class="w-2.5 h-2.5 rounded-full border shrink-0"></span>
                  <h3 class="font-heading text-[13px] font-bold truncate ${isSelected ? 'text-moss dark:text-[#98BA9D]' : ''}">
                    ${escapeHtml(n.title || 'Ghi chú chưa đặt tên')}
                  </h3>
                </div>
                <div class="flex items-center gap-1 shrink-0">
                  ${hasAlarm ? `<span class="text-amber-600 dark:text-amber-400" title="Có báo thức"><svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/></svg></span>` : ''}
                  ${hasImg ? `<span class="text-coffeeSoft/70 dark:text-[#A99B8F]" title="Có hình ảnh"><svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/></svg></span>` : ''}
                  ${n.pinned ? `<span class="text-amber-500" title="Đã ghim"><svg class="w-3.5 h-3.5 fill-current" viewBox="0 0 24 24"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg></span>` : ''}
                </div>
              </div>
              <p class="text-xs text-coffeeSoft dark:text-[#A99B8F] line-clamp-2 leading-relaxed mb-2">
                ${escapeHtml(snippet)}
              </p>
              <div class="flex items-center justify-between text-[10px] text-coffeeSoft/80 dark:text-[#8E8176]">
                <span class="px-2 py-0.5 rounded-md bg-ivory dark:bg-darkBg font-medium">${escapeHtml(n.topic)}</span>
                <span>${formatShortTime(n.updatedAt)}</span>
              </div>
            </div>
          `;
        })
        .join('');
    }

    function escapeHtml(str) {
      return (str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    /*************************************************************************
     * 7. RENDER KHUNG SOẠN THẢO GHI CHÚ BÊN PHẢI
     *************************************************************************/
    function renderEditor() {
      const note = getActiveNote();
      const emptyEl = document.getElementById('emptyState');
      const cardEl = document.getElementById('editorCard');

      if (!note) {
        emptyEl.classList.remove('hidden');
        emptyEl.classList.add('flex');
        cardEl.classList.add('hidden');
        return;
      }

      emptyEl.classList.add('hidden');
      emptyEl.classList.remove('flex');
      cardEl.classList.remove('hidden');

      // Áp dụng màu nhãn giấy
      PAPER_COLORS.forEach((c) => cardEl.classList.remove(`paper-${c.id}`));
      cardEl.classList.add(`paper-${note.color || 'cream'}`);

      // Nút chọn màu trong thanh công cụ
      const picker = document.getElementById('editorColorPicker');
      picker.innerHTML = PAPER_COLORS.map((c) => {
        const active = (note.color || 'cream') === c.id;
        return `
          <button
            onclick="changeNoteColor('${c.id}')"
            title="Màu giấy: ${c.name}"
            style="background-color: ${c.dot}; border-color: ${active ? '#2D3A2F' : c.border}"
            class="w-4 h-4 rounded-full border-2 transition ${active ? 'scale-110 ring-2 ring-moss/30 dark:ring-[#7CA082]' : 'hover:scale-105'}"
          ></button>
        `;
      }).join('');

      document.getElementById('editorTitle').value = note.title || '';
      document.getElementById('editorTopic').value = note.topic || 'Cá nhân';
      document.getElementById('editorTags').value = note.tags || '';
      document.getElementById('editorContent').value = note.content || '';
      document.getElementById('updatedAtText').textContent = `Đã lưu lúc ${formatUpdatedAt(note.updatedAt)}`;
      document.getElementById('wordCountText').textContent = `${countWords(note.content)} từ`;

      // Trạng thái ghim
      const starIcon = document.getElementById('pinStarIcon');
      const pinBtn = document.getElementById('pinNoteBtn');
      if (note.pinned) {
        starIcon.classList.add('fill-amber-500', 'text-amber-500');
        pinBtn.classList.add('bg-amber-50', 'dark:bg-amber-900/20');
      } else {
        starIcon.classList.remove('fill-amber-500', 'text-amber-500');
        pinBtn.classList.remove('bg-amber-50', 'dark:bg-amber-900/20');
      }

      // Trạng thái báo thức
      const badgeWrap = document.getElementById('alarmBadgeContainer');
      const badgeText = document.getElementById('alarmBadgeText');
      if (note.alarmTime && !note.alarmFired) {
        badgeWrap.classList.remove('hidden');
        badgeText.textContent = `Báo thức: ${formatAlarmLabel(note.alarmTime)}`;
      } else {
        badgeWrap.classList.add('hidden');
      }

      // Hình ảnh đính kèm
      renderNoteImages(note);
      updateActiveAlarmsBadge();
    }

    function renderNoteImages(note) {
      const wrap = document.getElementById('noteImagesContainer');
      const grid = document.getElementById('noteImagesGrid');
      const imgs = note.images || [];
      if (imgs.length === 0) {
        wrap.classList.add('hidden');
        grid.innerHTML = '';
        return;
      }
      wrap.classList.remove('hidden');
      grid.innerHTML = imgs
        .map(
          (src, idx) => `
          <div class="group relative rounded-xl overflow-hidden border border-black/10 dark:border-white/10 bg-black/5 aspect-[4/3]">
            <img src="${src}" alt="Ảnh đính kèm ${idx + 1}" class="w-full h-full object-cover cursor-zoom-in transition duration-200 group-hover:scale-[1.02]" onclick="openLightbox('${src}')" />
            <button
              onclick="removeNoteImage(${idx})"
              title="Xóa ảnh này"
              class="absolute top-1.5 right-1.5 w-6 h-6 rounded-full bg-black/60 text-white flex items-center justify-center opacity-0 group-hover:opacity-100 transition hover:bg-red-600"
            >
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
          </div>
        `
        )
        .join('');
    }

    function openLightbox(src) {
      document.getElementById('lightboxImg').src = src;
      document.getElementById('imageLightbox').classList.remove('hidden');
    }

    /*************************************************************************
     * 8. THAO TÁC TRÊN GHI CHÚ & TỰ ĐỘNG LƯU
     *************************************************************************/
    function selectNote(id) {
      activeNoteId = id;
      renderNotesList();
      renderEditor();

      // Trên màn hình nhỏ: ẩn sidebar, hiện khung soạn thảo
      if (window.innerWidth < 768) {
        document.getElementById('sidebarPanel').classList.add('hidden');
        document.getElementById('editorPanel').classList.remove('hidden');
        document.getElementById('editorPanel').classList.add('flex');
        document.getElementById('mobileBackBtn').classList.remove('hidden');
      }
    }

    function createNewNote(prefill = {}) {
      const newNote = {
        id: 'note-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
        title: prefill.title || '',
        topic: prefill.topic || (selectedTopicFilter !== 'Tất cả' ? selectedTopicFilter : 'Cá nhân'),
        color: prefill.color || 'cream',
        tags: prefill.tags || '',
        pinned: false,
        content: prefill.content || '',
        images: [],
        alarmTime: null,
        alarmFired: false,
        updatedAt: Date.now(),
      };
      notes.unshift(newNote);
      persistNotes();
      selectNote(newNote.id);
      setTimeout(() => document.getElementById('editorTitle').focus(), 50);
    }

    function scheduleAutoSave() {
      const note = getActiveNote();
      if (!note) return;

      document.getElementById('updatedAtText').textContent = 'Đang lưu...';
      clearTimeout(saveTimer);
      saveTimer = setTimeout(() => {
        note.title = document.getElementById('editorTitle').value;
        note.topic = document.getElementById('editorTopic').value;
        note.tags = document.getElementById('editorTags').value;
        note.content = document.getElementById('editorContent').value;
        note.updatedAt = Date.now();
        persistNotes();
        document.getElementById('updatedAtText').textContent = `Đã lưu lúc ${formatUpdatedAt(note.updatedAt)}`;
        document.getElementById('wordCountText').textContent = `${countWords(note.content)} từ`;
        renderNotesList();
      }, 280);
    }

    function changeNoteColor(colorId) {
      const note = getActiveNote();
      if (!note) return;
      note.color = colorId;
      note.updatedAt = Date.now();
      persistNotes();
      renderEditor();
      renderNotesList();
    }

    function togglePinActiveNote() {
      const note = getActiveNote();
      if (!note) return;
      note.pinned = !note.pinned;
      note.updatedAt = Date.now();
      persistNotes();
      renderEditor();
      renderNotesList();
    }

    function deleteActiveNote() {
      const note = getActiveNote();
      if (!note) return;
      const name = note.title ? `"${note.title}"` : 'ghi chú này';
      if (!confirm(`Bạn có chắc muốn xóa ${name} không?`)) return;
      notes = notes.filter((n) => n.id !== note.id);
      persistNotes();
      const next = getFilteredNotes()[0] || notes[0] || null;
      activeNoteId = next ? next.id : null;
      renderNotesList();
      renderEditor();
      if (window.innerWidth < 768 && !activeNoteId) {
        goBackToListMobile();
      }
    }

    function goBackToListMobile() {
      document.getElementById('sidebarPanel').classList.remove('hidden');
      document.getElementById('editorPanel').classList.add('hidden');
      document.getElementById('editorPanel').classList.remove('flex');
      document.getElementById('mobileBackBtn').classList.add('hidden');
    }

    function setTopicFilter(t) {
      selectedTopicFilter = t;
      renderFilters();
      renderNotesList();
    }

    function setColorFilter(c) {
      selectedColorFilter = c;
      renderFilters();
      renderNotesList();
    }

    /*************************************************************************
     * 9. CHÈN & NÉN HÌNH ẢNH (Upload + Ctrl+V)
     *************************************************************************/
    function compressAndAddImage(file) {
      const note = getActiveNote();
      if (!note || !file || !file.type.startsWith('image/')) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        const img = new Image();
        img.onload = () => {
          const maxW = 1100;
          let w = img.width;
          let h = img.height;
          if (w > maxW) {
            h = Math.round((h * maxW) / w);
            w = maxW;
          }
          const canvas = document.createElement('canvas');
          canvas.width = w;
          canvas.height = h;
          const ctx = canvas.getContext('2d');
          ctx.drawImage(img, 0, 0, w, h);
          const dataUrl = canvas.toDataURL('image/jpeg', 0.82);
          note.images = note.images || [];
          note.images.push(dataUrl);
          note.updatedAt = Date.now();
          persistNotes();
          renderEditor();
          renderNotesList();
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    function removeNoteImage(idx) {
      const note = getActiveNote();
      if (!note || !note.images) return;
      note.images.splice(idx, 1);
      note.updatedAt = Date.now();
      persistNotes();
      renderEditor();
      renderNotesList();
    }

    /*************************************************************************
     * 10. HỆ THỐNG ĐẶT BÁO THỨC & CHUÔNG NHẮC WEB AUDIO
     *************************************************************************/
    function playChime() {
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        const ctx = new AudioCtx();
        const freqs = [523.25, 659.25, 783.99]; // C5 - E5 - G5 ấm áp
        freqs.forEach((f, i) => {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(f, ctx.currentTime + i * 0.16);
          gain.gain.setValueAtTime(0.001, ctx.currentTime + i * 0.16);
          gain.gain.exponentialRampToValueAtTime(0.16, ctx.currentTime + i * 0.16 + 0.03);
          gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + i * 0.16 + 0.7);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(ctx.currentTime + i * 0.16);
          osc.stop(ctx.currentTime + i * 0.16 + 0.75);
        });
      } catch (e) {
        // Bỏ qua nếu trình duyệt chặn autoplay trước khi tương tác
      }
    }

    function updateActiveAlarmsBadge() {
      const active = notes.filter((n) => n.alarmTime && !n.alarmFired);
      const btn = document.getElementById('activeAlarmsBtn');
      const countEl = document.getElementById('activeAlarmsCount');
      if (active.length > 0) {
        btn.classList.remove('hidden');
        btn.classList.add('flex');
        countEl.textContent = `${active.length} báo thức`;
      } else {
        btn.classList.add('hidden');
        btn.classList.remove('flex');
      }
    }

    function checkAlarms() {
      const now = Date.now();
      for (const n of notes) {
        if (n.alarmTime && !n.alarmFired) {
          const target = new Date(n.alarmTime).getTime();
          if (!isNaN(target) && target <= now && !ringingNoteId) {
            triggerAlarmModal(n);
            break;
          }
        }
      }
    }

    function triggerAlarmModal(note) {
      ringingNoteId = note.id;
      document.getElementById('ringNoteTitle').textContent = note.title || 'Ghi chú chưa đặt tên';
      document.getElementById('ringNoteSnippet').textContent = (note.content || '').slice(0, 110) || 'Đã đến giờ xem lại ghi chú này.';
      document.getElementById('alarmRingModal').classList.remove('hidden');

      playChime();
      clearInterval(ringSoundInterval);
      ringSoundInterval = setInterval(playChime, 3200);

      if ('Notification' in window && Notification.permission === 'granted') {
        new Notification('Nhắc nhở Sổ Ghi Chú', { body: note.title || 'Đã đến giờ nhắc nhở!' });
      }
    }

    function stopRinging(action) {
      clearInterval(ringSoundInterval);
      document.getElementById('alarmRingModal').classList.add('hidden');
      const note = notes.find((n) => n.id === ringingNoteId);
      if (note) {
        if (action === 'snooze') {
          const next = new Date(Date.now() + 5 * 60 * 1000);
          const localIso = new Date(next.getTime() - next.getTimezoneOffset() * 60000).toISOString().slice(0, 16);
          note.alarmTime = localIso;
          note.alarmFired = false;
        } else {
          note.alarmFired = true;
          note.alarmTime = null;
        }
        persistNotes();
        renderEditor();
        renderNotesList();
        if (action === 'open') selectNote(note.id);
      }
      ringingNoteId = null;
    }

    /*************************************************************************
     * 11. TỜ LỊCH VIỆT NAM & NGÀY NGHỈ LỄ
     *************************************************************************/
    function updateHeaderDate() {
      const now = new Date();
      const dd = String(now.getDate()).padStart(2, '0');
      const mm = String(now.getMonth() + 1).padStart(2, '0');
      const lunar = convertSolar2Lunar(now.getDate(), now.getMonth() + 1, now.getFullYear());
      document.getElementById('headerTodayText').textContent = `${dd}/${mm} (${lunar.day}/${lunar.month} ÂL) • Lịch VN`;
    }

    function computeNextHolidayCountdown() {
      const nowZero = new Date(today.getFullYear(), today.getMonth(), today.getDate());
      const all = [...(VN_HOLIDAYS[2026] || []), ...(VN_HOLIDAYS[2027] || [])];
      for (const h of all) {
        const [y, m, d] = h.start.split('-').map(Number);
        const startDt = new Date(y, m - 1, d);
        const diffDays = Math.round((startDt - nowZero) / (1000 * 60 * 60 * 24));
        if (diffDays >= 0) {
          if (diffDays === 0) return `Hôm nay là dịp nghỉ lễ: ${h.name}`;
          return `Sắp tới: ${h.name} (${String(d).padStart(2, '0')}/${String(m).padStart(2, '0')}/${y}) — Còn ${diffDays} ngày`;
        }
      }
      return 'Lịch Âm Dương & Các ngày nghỉ lễ chính thức tại Việt Nam';
    }

    function renderCalendarModal() {
      document.getElementById('nextHolidayCountdown').textContent = computeNextHolidayCountdown();

      const monthNames = [
        'Tháng 1', 'Tháng 2', 'Tháng 3', 'Tháng 4', 'Tháng 5', 'Tháng 6',
        'Tháng 7', 'Tháng 8', 'Tháng 9', 'Tháng 10', 'Tháng 11', 'Tháng 12'
      ];
      document.getElementById('calMonthTitle').textContent = `${monthNames[calViewMonth]}, ${calViewYear}`;

      const midLunar = convertSolar2Lunar(15, calViewMonth + 1, calViewYear);
      document.getElementById('calLunarMonthTitle').textContent = `Tháng ${midLunar.month} năm ${midLunar.year} Âm lịch`;

      const firstDay = new Date(calViewYear, calViewMonth, 1);
      // Chuyển Chủ Nhật (0) thành 6, Thứ Hai (1) thành 0
      const startOffset = (firstDay.getDay() + 6) % 7;
      const daysInMonth = new Date(calViewYear, calViewMonth + 1, 0).getDate();
      const todayIso = toIsoDate(today);

      let cellsHtml = '';
      for (let i = 0; i < startOffset; i++) {
        cellsHtml += `<div class="h-14 sm:h-16 rounded-xl"></div>`;
      }

      for (let d = 1; d <= daysInMonth; d++) {
        const iso = `${calViewYear}-${String(calViewMonth + 1).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
        const lunar = convertSolar2Lunar(d, calViewMonth + 1, calViewYear);
        const holiday = getHolidayInfoForDate(iso);
        const isToday = iso === todayIso;
        const isSelected = iso === calSelectedIso;
        const dow = (startOffset + d - 1) % 7; // 5=T7, 6=CN
        const isSun = dow === 6;

        const lunarStr = lunar.day === 1 ? `${lunar.day}/${lunar.month}` : `${lunar.day}`;

        let cellStyle = 'bg-white/75 dark:bg-darkCard/60 border-[#ECE4D7] dark:border-[#322721] hover:border-moss/50';
        if (holiday) {
          cellStyle = 'bg-red-50/95 dark:bg-red-950/35 border-red-300/80 dark:border-red-800/60';
        }
        if (isSelected) {
          cellStyle += ' ring-2 ring-moss dark:ring-[#82A888]';
        }

        cellsHtml += `
          <button
            onclick="selectCalendarDate('${iso}')"
            class="h-14 sm:h-16 rounded-xl border p-1.5 flex flex-col justify-between text-left transition relative ${cellStyle}"
            title="${holiday ? holiday.name : ''}"
          >
            <div class="flex items-center justify-between w-full">
              <span class="text-xs sm:text-sm font-bold leading-none ${
                isToday
                  ? 'px-1.5 py-0.5 rounded-md bg-moss text-[#FDFBF7] dark:bg-[#5B7B60]'
                  : holiday || isSun
                  ? 'text-red-700 dark:text-red-400'
                  : ''
              }">${d}</span>
              ${holiday ? `<span class="w-1.5 h-1.5 rounded-full bg-red-600 dark:bg-red-400"></span>` : ''}
            </div>
            <div class="flex items-center justify-between w-full text-[10px]">
              <span class="${lunar.day === 1 || lunar.day === 15 ? 'text-amber-700 dark:text-amber-400 font-semibold' : 'text-coffeeSoft/80 dark:text-[#96897E]'}">${lunarStr}</span>
              ${holiday ? `<span class="hidden sm:inline text-[9px] font-medium text-red-700 dark:text-red-300 truncate max-w-[46px]">Nghỉ</span>` : ''}
            </div>
          </button>
        `;
      }
      document.getElementById('calGrid').innerHTML = cellsHtml;
      renderSelectedDateInfo();
      renderHolidayList();
    }

    function selectCalendarDate(iso) {
      calSelectedIso = iso;
      renderCalendarModal();
    }

    function renderSelectedDateInfo() {
      const [y, m, d] = calSelectedIso.split('-').map(Number);
      const dt = new Date(y, m - 1, d);
      const weekdayNames = ['Chủ Nhật', 'Thứ Hai', 'Thứ Ba', 'Thứ Tư', 'Thứ Năm', 'Thứ Sáu', 'Thứ Bảy'];
      const lunar = convertSolar2Lunar(d, m, y);
      const holiday = getHolidayInfoForDate(calSelectedIso);

      document.getElementById('selSolarText').textContent =
        `${weekdayNames[dt.getDay()]}, ngày ${String(d).padStart(2, '0')}/${String(m).padStart(2, '0')}/${y}`;
      document.getElementById('selLunarText').textContent =
        `Âm lịch: Ngày ${lunar.day} tháng ${lunar.month} năm ${lunar.year}${lunar.leap ? ' (nhuận)' : ''}`;

      const holEl = document.getElementById('selHolidayText');
      if (holiday) {
        holEl.classList.remove('hidden');
        holEl.textContent = `Dịp nghỉ lễ: ${holiday.name}`;
      } else {
        holEl.classList.add('hidden');
      }
    }

    function renderHolidayList() {
      document.querySelectorAll('.hol-year-btn').forEach((btn) => {
        const y = Number(btn.dataset.holYear);
        if (y === holListYear) {
          btn.classList.add('bg-moss', 'text-[#FDFBF7]', 'dark:bg-[#49634D]');
          btn.classList.remove('text-coffeeSoft', 'dark:text-[#A99B8F]');
        } else {
          btn.classList.remove('bg-moss', 'text-[#FDFBF7]', 'dark:bg-[#49634D]');
          btn.classList.add('text-coffeeSoft', 'dark:text-[#A99B8F]');
        }
      });

      const list = VN_HOLIDAYS[holListYear] || [];
      document.getElementById('holidayListContainer').innerHTML = list
        .map((h) => {
          const [y, m, d] = h.start.split('-').map(Number);
          const isInView = y === calViewYear && m - 1 === calViewMonth;
          return `
            <button
              onclick="jumpCalendarTo('${h.start}')"
              class="w-full text-left p-3 rounded-xl border transition ${
                isInView
                  ? 'bg-red-50/70 dark:bg-red-950/30 border-red-300/70 dark:border-red-800/60'
                  : 'bg-white/80 dark:bg-darkCard border-[#EAE2D4] dark:border-[#342923] hover:border-moss/40'
              }"
            >
              <div class="flex items-center justify-between gap-2 mb-0.5">
                <span class="text-xs font-bold text-red-800 dark:text-red-300">${h.name}</span>
                <span class="text-[11px] font-semibold px-2 py-0.5 rounded-md bg-ivory dark:bg-darkBg shrink-0">
                  ${String(d).padStart(2, '0')}/${String(m).padStart(2, '0')}
                </span>
              </div>
              <p class="text-[11px] text-coffeeSoft dark:text-[#A99B8F] leading-snug">${h.desc}</p>
            </button>
          `;
        })
        .join('');
    }

    function jumpCalendarTo(iso) {
      const [y, m] = iso.split('-').map(Number);
      calViewYear = y;
      calViewMonth = m - 1;
      calSelectedIso = iso;
      renderCalendarModal();
    }

    /*************************************************************************
     * 12. GẮN SỰ KIỆN & KHỞI CHẠY
     *************************************************************************/
    function bindEvents() {
      document.getElementById('themeToggleBtn').addEventListener('click', toggleTheme);
      document.getElementById('newNoteBtn').addEventListener('click', () => createNewNote());
      document.getElementById('mobileBackBtn').addEventListener('click', goBackToListMobile);

      // Tìm kiếm
      const searchEl = document.getElementById('searchInput');
      const clearBtn = document.getElementById('clearSearchBtn');
      searchEl.addEventListener('input', (e) => {
        searchQuery = e.target.value;
        clearBtn.classList.toggle('hidden', !searchQuery);
        renderNotesList();
      });
      clearBtn.addEventListener('click', () => {
        searchQuery = '';
        searchEl.value = '';
        clearBtn.classList.add('hidden');
        renderNotesList();
      });

      // Lọc ghim
      document.getElementById('pinFilterBtn').addEventListener('click', () => {
        filterPinnedOnly = !filterPinnedOnly;
        renderFilters();
        renderNotesList();
      });

      // Tự động lưu khi gõ
      document.getElementById('editorTitle').addEventListener('input', scheduleAutoSave);
      document.getElementById('editorTopic').addEventListener('change', scheduleAutoSave);
      document.getElementById('editorTags').addEventListener('input', scheduleAutoSave);
      document.getElementById('editorContent').addEventListener('input', scheduleAutoSave);

      // Ghim & Xóa
      document.getElementById('pinNoteBtn').addEventListener('click', togglePinActiveNote);
      document.getElementById('deleteNoteBtn').addEventListener('click', deleteActiveNote);

      // Chèn ảnh từ file & dán Ctrl+V
      const imgInput = document.getElementById('imageFileInput');
      document.getElementById('insertImageBtn').addEventListener('click', () => imgInput.click());
      imgInput.addEventListener('change', (e) => {
        Array.from(e.target.files).forEach(compressAndAddImage);
        imgInput.value = '';
      });
      document.getElementById('editorContent').addEventListener('paste', (e) => {
        const items = e.clipboardData && e.clipboardData.items;
        if (!items) return;
        for (const item of items) {
          if (item.type.startsWith('image/')) {
            e.preventDefault();
            compressAndAddImage(item.getAsFile());
          }
        }
      });

      // Popover đặt báo thức
      const alarmPop = document.getElementById('alarmPopover');
      const alarmInput = document.getElementById('alarmDatetimeInput');
      document.getElementById('alarmToggleBtn').addEventListener('click', (e) => {
        e.stopPropagation();
        const note = getActiveNote();
        if (!note) return;
        if (note.alarmTime) {
          alarmInput.value = note.alarmTime;
        } else {
          const def = new Date(Date.now() + 10 * 60 * 1000);
          alarmInput.value = new Date(def.getTime() - def.getTimezoneOffset() * 60000).toISOString().slice(0, 16);
        }
        alarmPop.classList.toggle('hidden');
      });
      document.getElementById('closeAlarmPopover').addEventListener('click', () => alarmPop.classList.add('hidden'));
      document.addEventListener('click', (e) => {
        if (!alarmPop.contains(e.target) && e.target.id !== 'alarmToggleBtn') {
          alarmPop.classList.add('hidden');
        }
      });

      document.getElementById('saveAlarmBtn').addEventListener('click', () => {
        const note = getActiveNote();
        if (!note) return;
        const val = alarmInput.value;
        if (!val) return;
        note.alarmTime = val;
        note.alarmFired = false;
        note.updatedAt = Date.now();
        persistNotes();
        alarmPop.classList.add('hidden');
        renderEditor();
        renderNotesList();
        if ('Notification' in window && Notification.permission === 'default') {
          Notification.requestPermission();
        }
      });

      document.getElementById('clearAlarmBtn').addEventListener('click', () => {
        const note = getActiveNote();
        if (!note) return;
        note.alarmTime = null;
        note.alarmFired = false;
        persistNotes();
        alarmPop.classList.add('hidden');
        renderEditor();
        renderNotesList();
      });

      document.getElementById('activeAlarmsBtn').addEventListener('click', () => {
        const nextAlarmNote = notes.find((n) => n.alarmTime && !n.alarmFired);
        if (nextAlarmNote) selectNote(nextAlarmNote.id);
      });

      // Xử lý chuông báo thức đang reo
      document.getElementById('ringOpenNoteBtn').addEventListener('click', () => stopRinging('open'));
      document.getElementById('ringSnoozeBtn').addEventListener('click', () => stopRinging('snooze'));
      document.getElementById('ringDismissBtn').addEventListener('click', () => stopRinging('dismiss'));

      // Modal Tờ lịch Việt Nam
      const calModal = document.getElementById('calendarModal');
      document.getElementById('openCalendarBtn').addEventListener('click', () => {
        calModal.classList.remove('hidden');
        renderCalendarModal();
      });
      document.getElementById('closeCalendarBtn').addEventListener('click', () => calModal.classList.add('hidden'));
      calModal.addEventListener('click', (e) => {
        if (e.target === calModal) calModal.classList.add('hidden');
      });

      document.getElementById('calPrevMonth').addEventListener('click', () => {
        calViewMonth--;
        if (calViewMonth < 0) { calViewMonth = 11; calViewYear--; }
        renderCalendarModal();
      });
      document.getElementById('calNextMonth').addEventListener('click', () => {
        calViewMonth++;
        if (calViewMonth > 11) { calViewMonth = 0; calViewYear++; }
        renderCalendarModal();
      });
      document.getElementById('calTodayBtn').addEventListener('click', () => {
        calViewYear = today.getFullYear();
        calViewMonth = today.getMonth();
        calSelectedIso = toIsoDate(today);
        renderCalendarModal();
      });

      document.querySelectorAll('.hol-year-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          holListYear = Number(btn.dataset.holYear);
          renderHolidayList();
        });
      });

      document.getElementById('createNoteForDateBtn').addEventListener('click', () => {
        const [y, m, d] = calSelectedIso.split('-').map(Number);
        const lunar = convertSolar2Lunar(d, m, y);
        const holiday = getHolidayInfoForDate(calSelectedIso);
        const dateLabel = `${String(d).padStart(2, '0')}/${String(m).padStart(2, '0')}/${y}`;
        calModal.classList.add('hidden');
        createNewNote({
          title: holiday ? `${dateLabel}: ${holiday.name}` : `Ghi chú ngày ${dateLabel}`,
          topic: 'Cá nhân',
          tags: `#lịch-trình`,
          content: `Ngày dương: ${dateLabel}\nNgày âm: ${lunar.day}/${lunar.month}/${lunar.year} Âm lịch${holiday ? `\nDịp lễ: ${holiday.name}` : ''}\n\nNội dung ghi chú:\n- `,
        });
      });
    }

    // Khởi chạy ứng dụng
    initTheme();
    loadNotes();
    updateHeaderDate();
    renderFilters();
    const initialList = getFilteredNotes();
    activeNoteId = initialList.length > 0 ? initialList[0].id : null;
    renderNotesList();
    renderEditor();
    bindEvents();

    // Kiểm tra báo thức mỗi 2 giây
    setInterval(checkAlarms, 2000);
  </script>
</body>
</html>
