# CSS Layout - Flexbox, Grid và Positioning

## Mục Lục
1. [CSS Layout Cơ Bản](#css-layout-cơ-bản)
2. [Flexbox Layout](#flexbox-layout)
3. [CSS Grid Layout](#css-grid-layout)
4. [Positioning Advanced](#positioning-advanced)
5. [Responsive Design](#responsive-design)
6. [Layout Patterns](#layout-patterns)

## CSS Layout Cơ Bản

### Normal Flow
```css
/* Block elements - chiếm toàn bộ chiều rộng */
div, p, h1, section {
    display: block;
    width: 100%;
    margin-bottom: 1rem;
}

/* Inline elements - chỉ chiếm không gian cần thiết */
span, a, strong, em {
    display: inline;
}

/* Inline-block - kết hợp cả hai */
.inline-block {
    display: inline-block;
    width: 200px;
    height: 100px;
    vertical-align: top;
}
```

### Float Layout (Cũ)
```css
/* Container clearfix */
.clearfix::after {
    content: "";
    display: table;
    clear: both;
}

/* Float columns */
.col-left {
    float: left;
    width: 30%;
}

.col-right {
    float: right;
    width: 70%;
}

/* Clear float */
.clear {
    clear: both;
}
```

## Flexbox Layout

### 1. Flex Container (Parent)
```css
.flex-container {
    display: flex;
    
    /* Hướng của flex items */
    flex-direction: row;          /* Mặc định - ngang từ trái sang phải */
    flex-direction: row-reverse;  /* Ngang từ phải sang trái */
    flex-direction: column;       /* Dọc từ trên xuống dưới */
    flex-direction: column-reverse; /* Dọc từ dưới lên trên */
    
    /* Xuống dòng */
    flex-wrap: nowrap;           /* Mặc định - không xuống dòng */
    flex-wrap: wrap;             /* Xuống dòng khi cần */
    flex-wrap: wrap-reverse;     /* Xuống dòng ngược */
    
    /* Shorthand cho direction + wrap */
    flex-flow: row wrap;
    
    /* Căn chỉnh theo trục chính (main axis) */
    justify-content: flex-start;    /* Mặc định - đầu trục */
    justify-content: flex-end;      /* Cuối trục */
    justify-content: center;        /* Giữa trục */
    justify-content: space-between; /* Cách đều, không có space ở 2 đầu */
    justify-content: space-around;  /* Cách đều, có space ở 2 đầu */
    justify-content: space-evenly;  /* Cách đều hoàn toàn */
    
    /* Căn chỉnh theo trục phụ (cross axis) */
    align-items: stretch;        /* Mặc định - kéo giãn */
    align-items: flex-start;     /* Đầu trục phụ */
    align-items: flex-end;       /* Cuối trục phụ */
    align-items: center;         /* Giữa trục phụ */
    align-items: baseline;       /* Căn theo baseline của text */
    
    /* Căn chỉnh các dòng khi có wrap */
    align-content: stretch;      /* Mặc định */
    align-content: flex-start;
    align-content: flex-end;
    align-content: center;
    align-content: space-between;
    align-content: space-around;
    
    /* Gap giữa các items */
    gap: 1rem;                   /* Gap cho cả row và column */
    row-gap: 1rem;              /* Gap cho row */
    column-gap: 2rem;           /* Gap cho column */
}
```

### 2. Flex Items (Children)
```css
.flex-item {
    /* Tỷ lệ phóng to */
    flex-grow: 0;               /* Mặc định - không phóng to */
    flex-grow: 1;               /* Phóng to bằng nhau */
    flex-grow: 2;               /* Phóng to gấp đôi */
    
    /* Tỷ lệ thu nhỏ */
    flex-shrink: 1;             /* Mặc định - thu nhỏ bằng nhau */
    flex-shrink: 0;             /* Không thu nhỏ */
    flex-shrink: 2;             /* Thu nhỏ gấp đôi */
    
    /* Kích thước cơ bản */
    flex-basis: auto;           /* Mặc định - theo content */
    flex-basis: 200px;          /* Kích thước cố định */
    flex-basis: 30%;            /* Phần trăm */
    
    /* Shorthand cho grow shrink basis */
    flex: 1;                    /* flex: 1 1 0% */
    flex: 0 0 200px;           /* Cố định 200px */
    flex: 1 0 auto;            /* Phóng to, không thu nhỏ */
    
    /* Căn chỉnh riêng cho item này */
    align-self: auto;           /* Mặc định - theo container */
    align-self: flex-start;
    align-self: flex-end;
    align-self: center;
    align-self: stretch;
    
    /* Thứ tự hiển thị */
    order: 0;                   /* Mặc định */
    order: 1;                   /* Hiển thị sau */
    order: -1;                  /* Hiển thị trước */
}
```

### 3. Flexbox Examples
```css
/* Navbar horizontal */
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem;
}

.navbar .logo {
    flex-shrink: 0;
}

.navbar .nav-links {
    display: flex;
    gap: 2rem;
    list-style: none;
}

/* Card layout */
.card-container {
    display: flex;
    flex-wrap: wrap;
    gap: 2rem;
    justify-content: center;
}

.card {
    flex: 0 0 300px;           /* Cố định 300px width */
    max-width: 100%;
}

/* Centering content */
.center-content {
    display: flex;
    justify-content: center;    /* Căn giữa ngang */
    align-items: center;        /* Căn giữa dọc */
    min-height: 100vh;
}

/* Sidebar layout */
.sidebar-layout {
    display: flex;
    min-height: 100vh;
}

.sidebar {
    flex: 0 0 250px;           /* Cố định 250px */
    background: #f0f0f0;
}

.main-content {
    flex: 1;                   /* Chiếm phần còn lại */
    padding: 2rem;
}
```

## CSS Grid Layout

### 1. Grid Container
```css
.grid-container {
    display: grid;
    
    /* Định nghĩa columns */
    grid-template-columns: 200px 1fr 100px;           /* Cố định + flexible + cố định */
    grid-template-columns: repeat(3, 1fr);             /* 3 cột bằng nhau */
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); /* Responsive */
    grid-template-columns: 1fr 2fr 1fr;                /* Tỷ lệ 1:2:1 */
    
    /* Định nghĩa rows */
    grid-template-rows: 60px 1fr 40px;                 /* Header + content + footer */
    grid-template-rows: repeat(4, 100px);              /* 4 hàng 100px */
    grid-template-rows: auto 1fr auto;                 /* Auto size */
    
    /* Gap giữa các ô */
    gap: 1rem;                    /* Gap cho cả row và column */
    row-gap: 1rem;               /* Gap cho row */
    column-gap: 2rem;            /* Gap cho column */
    
    /* Căn chỉnh toàn bộ grid */
    justify-content: start;       /* Căn trái */
    justify-content: end;         /* Căn phải */
    justify-content: center;      /* Căn giữa */
    justify-content: stretch;     /* Kéo giãn */
    justify-content: space-around;
    justify-content: space-between;
    justify-content: space-evenly;
    
    align-content: start;         /* Căn trên */
    align-content: end;           /* Căn dưới */
    align-content: center;        /* Căn giữa */
    align-content: stretch;       /* Kéo giãn */
    
    /* Căn chỉnh items trong ô */
    justify-items: start;         /* Căn trái trong ô */
    justify-items: end;           /* Căn phải trong ô */
    justify-items: center;        /* Căn giữa trong ô */
    justify-items: stretch;       /* Kéo giãn trong ô */
    
    align-items: start;           /* Căn trên trong ô */
    align-items: end;             /* Căn dưới trong ô */
    align-items: center;          /* Căn giữa trong ô */
    align-items: stretch;         /* Kéo giãn trong ô */
}
```

### 2. Grid Areas (Template)
```css
.grid-layout {
    display: grid;
    grid-template-areas: 
        "header header header"
        "sidebar main main"
        "footer footer footer";
    grid-template-columns: 200px 1fr 1fr;
    grid-template-rows: 60px 1fr 40px;
    gap: 1rem;
    min-height: 100vh;
}

.header {
    grid-area: header;
    background: #333;
    color: white;
}

.sidebar {
    grid-area: sidebar;
    background: #f0f0f0;
}

.main {
    grid-area: main;
    background: white;
}

.footer {
    grid-area: footer;
    background: #666;
    color: white;
}
```

### 3. Grid Items
```css
.grid-item {
    /* Vị trí theo line numbers */
    grid-column-start: 1;
    grid-column-end: 3;          /* Từ line 1 đến line 3 */
    grid-row-start: 2;
    grid-row-end: 4;
    
    /* Shorthand */
    grid-column: 1 / 3;          /* Từ line 1 đến line 3 */
    grid-row: 2 / 4;             /* Từ line 2 đến line 4 */
    
    /* Span syntax */
    grid-column: span 2;         /* Chiếm 2 cột */
    grid-row: span 3;            /* Chiếm 3 hàng */
    
    /* Shorthand cho cả column và row */
    grid-area: 2 / 1 / 4 / 3;    /* row-start / col-start / row-end / col-end */
    
    /* Căn chỉnh riêng cho item này */
    justify-self: start;         /* Căn trái trong ô */
    justify-self: end;           /* Căn phải trong ô */
    justify-self: center;        /* Căn giữa trong ô */
    justify-self: stretch;       /* Kéo giãn trong ô */
    
    align-self: start;           /* Căn trên trong ô */
    align-self: end;             /* Căn dưới trong ô */
    align-self: center;          /* Căn giữa trong ô */
    align-self: stretch;         /* Kéo giãn trong ô */
}
```

### 4. Grid Examples
```css
/* Card grid responsive */
.card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
    padding: 2rem;
}

/* Gallery grid */
.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    grid-auto-rows: 200px;
    gap: 1rem;
}

.gallery-item:nth-child(3n) {
    grid-column: span 2;         /* Mỗi item thứ 3 chiếm 2 cột */
}

/* Dashboard layout */
.dashboard {
    display: grid;
    grid-template-areas:
        "header header header header"
        "sidebar main main aside"
        "footer footer footer footer";
    grid-template-columns: 200px 1fr 1fr 200px;
    grid-template-rows: 60px 1fr 40px;
    gap: 1rem;
    min-height: 100vh;
}
```

## Positioning Advanced

### 1. Static Position (Mặc định)
```css
.static {
    position: static;
    /* top, right, bottom, left không có tác dụng */
}
```

### 2. Relative Position
```css
.relative {
    position: relative;
    top: 10px;                   /* Di chuyển xuống 10px */
    left: 20px;                  /* Di chuyển sang phải 20px */
    z-index: 1;                  /* Layer cao hơn */
}
```

### 3. Absolute Position
```css
.container {
    position: relative;          /* Tạo containing block */
}

.absolute {
    position: absolute;
    top: 0;                      /* Cách top của container 0px */
    right: 0;                    /* Cách right của container 0px */
    width: 200px;
    height: 100px;
    z-index: 10;
}

/* Centering với absolute */
.center-absolute {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}
```

### 4. Fixed Position
```css
.fixed-header {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    height: 60px;
    background: white;
    z-index: 1000;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.fixed-sidebar {
    position: fixed;
    top: 60px;                   /* Dưới header */
    left: 0;
    width: 250px;
    height: calc(100vh - 60px);  /* Trừ đi height của header */
    overflow-y: auto;
}
```

### 5. Sticky Position
```css
.sticky-nav {
    position: sticky;
    top: 0;                      /* Dính ở top khi scroll */
    background: white;
    z-index: 100;
}

.sticky-sidebar {
    position: sticky;
    top: 2rem;                   /* Dính cách top 2rem */
    height: fit-content;
}
```

### 6. Z-Index và Stacking Context
```css
.stacking-context {
    position: relative;
    z-index: 0;                  /* Tạo stacking context mới */
}

.layer-1 {
    position: relative;
    z-index: 1;                  /* Layer thấp */
}

.layer-2 {
    position: relative;
    z-index: 2;                  /* Layer cao hơn */
}

.modal {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    z-index: 9999;              /* Layer cao nhất */
    background: rgba(0,0,0,0.5);
}
```

## Responsive Design

### 1. Media Queries
```css
/* Mobile first approach */
.container {
    padding: 1rem;
    max-width: 100%;
}

/* Tablet */
@media (min-width: 768px) {
    .container {
        padding: 2rem;
        max-width: 750px;
        margin: 0 auto;
    }
}

/* Desktop */
@media (min-width: 1024px) {
    .container {
        max-width: 1200px;
    }
}

/* Large desktop */
@media (min-width: 1200px) {
    .container {
        max-width: 1400px;
    }
}
```

### 2. Responsive Grid
```css
.responsive-grid {
    display: grid;
    gap: 1rem;
    
    /* Mobile: 1 column */
    grid-template-columns: 1fr;
}

@media (min-width: 768px) {
    .responsive-grid {
        /* Tablet: 2 columns */
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (min-width: 1024px) {
    .responsive-grid {
        /* Desktop: 3 columns */
        grid-template-columns: repeat(3, 1fr);
    }
}
```

### 3. Responsive Flexbox
```css
.flex-responsive {
    display: flex;
    flex-direction: column;      /* Mobile: stack vertically */
    gap: 1rem;
}

@media (min-width: 768px) {
    .flex-responsive {
        flex-direction: row;     /* Tablet+: horizontal */
    }
    
    .flex-item {
        flex: 1;                 /* Equal width */
    }
}
```

## Layout Patterns

### 1. Holy Grail Layout
```css
.holy-grail {
    display: grid;
    grid-template-areas:
        "header header header"
        "nav main aside"
        "footer footer footer";
    grid-template-columns: 200px 1fr 200px;
    grid-template-rows: auto 1fr auto;
    min-height: 100vh;
}

@media (max-width: 768px) {
    .holy-grail {
        grid-template-areas:
            "header"
            "nav"
            "main"
            "aside"
            "footer";
        grid-template-columns: 1fr;
    }
}
```

### 2. Card Layout
```css
.card-layout {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
    padding: 2rem;
}

.card {
    border: 1px solid #ddd;
    border-radius: 8px;
    overflow: hidden;
    transition: transform 0.3s ease;
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 25px rgba(0,0,0,0.1);
}
```

### 3. Masonry Layout (CSS Grid)
```css
.masonry {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    grid-auto-rows: 20px;
    gap: 1rem;
}

.masonry-item {
    border-radius: 8px;
    overflow: hidden;
}

.masonry-item.tall {
    grid-row: span 10;          /* Chiếm 10 rows */
}

.masonry-item.medium {
    grid-row: span 7;           /* Chiếm 7 rows */
}

.masonry-item.short {
    grid-row: span 5;           /* Chiếm 5 rows */
}
```

### 4. Sidebar Layout
```css
.sidebar-layout {
    display: grid;
    grid-template-columns: 250px 1fr;
    min-height: 100vh;
}

.sidebar {
    background: #f8f9fa;
    padding: 2rem;
    border-right: 1px solid #dee2e6;
}

.main-content {
    padding: 2rem;
}

@media (max-width: 768px) {
    .sidebar-layout {
        grid-template-columns: 1fr;
        grid-template-rows: auto 1fr;
    }
    
    .sidebar {
        border-right: none;
        border-bottom: 1px solid #dee2e6;
    }
}
```

## Kết Luận

CSS Layout với Flexbox và Grid cung cấp các công cụ mạnh mẽ để tạo ra các bố cục web hiện đại và responsive. Flexbox phù hợp cho layout 1 chiều (hàng hoặc cột), trong khi Grid excel trong layout 2 chiều (hàng và cột). Kết hợp cả hai sẽ giúp bạn tạo ra những giao diện web linh hoạt và chuyên nghiệp.
