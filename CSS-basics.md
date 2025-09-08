# CSS Cơ Bản - Hướng Dẫn Chi Tiết

## Mục Lục
1. [Giới Thiệu CSS](#giới-thiệu-css)
2. [Cách Thêm CSS](#cách-thêm-css)
3. [Selectors - Bộ Chọn](#selectors---bộ-chọn)
4. [Thuộc Tính Cơ Bản](#thuộc-tính-cơ-bản)
5. [Box Model](#box-model)
6. [Colors và Backgrounds](#colors-và-backgrounds)
7. [Typography](#typography)
8. [CSS Variables](#css-variables)

## Giới Thiệu CSS

**CSS (Cascading Style Sheets)** là ngôn ngữ định dạng được sử dụng để mô tả cách hiển thị của các phần tử HTML.

### Đặc Điểm Chính:
- **Cascading**: Quy tắc ưu tiên từ trên xuống dưới
- **Separation**: Tách biệt nội dung (HTML) và giao diện (CSS)
- **Reusable**: Có thể tái sử dụng cho nhiều phần tử
- **Responsive**: Hỗ trợ thiết kế đáp ứng

### Cú Pháp CSS:
```css
selector {
    property: value;
    property: value;
}
```

## Cách Thêm CSS

### 1. Inline CSS
```html
<p style="color: red; font-size: 16px;">Văn bản màu đỏ</p>
```
**Ưu điểm:** Ưu tiên cao nhất
**Nhược điểm:** Khó bảo trì, không tái sử dụng được

### 2. Internal CSS
```html
<head>
    <style>
        p {
            color: blue;
            font-size: 18px;
        }
    </style>
</head>
```
**Ưu điểm:** Áp dụng cho cả trang
**Nhược điểm:** Không tái sử dụng cho trang khác

### 3. External CSS (Khuyến nghị)
```html
<head>
    <link rel="stylesheet" href="./styles/main.css">
</head>
```
**Ưu điểm:** Tái sử dụng, dễ bảo trì, tách biệt code
**Nhược điểm:** Cần tải file riêng

### 4. Import CSS
```css
@import url("./base.css");
@import url("./theme.css");
```

## Selectors - Bộ Chọn

### 1. Basic Selectors

#### Element Selector
```css
/* Chọn tất cả thẻ p */
p {
    color: black;
}

/* Chọn tất cả thẻ h1 */
h1 {
    font-size: 2rem;
}
```

#### Class Selector
```css
/* Chọn phần tử có class="container" */
.container {
    max-width: 1200px;
    margin: 0 auto;
}

/* Chọn phần tử có nhiều class */
.btn.primary {
    background-color: blue;
}
```

#### ID Selector
```css
/* Chọn phần tử có id="header" */
#header {
    background-color: #f0f0f0;
}
```

#### Universal Selector
```css
/* Chọn tất cả phần tử */
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}
```

### 2. Attribute Selectors
```css
/* Chọn input có type="text" */
input[type="text"] {
    border: 1px solid #ccc;
}

/* Chọn link có href bắt đầu bằng "https" */
a[href^="https"] {
    color: green;
}

/* Chọn img có alt chứa "icon" */
img[alt*="icon"] {
    width: 24px;
    height: 24px;
}

/* Chọn file có đuôi .pdf */
a[href$=".pdf"] {
    background: url('pdf-icon.png') no-repeat;
}
```

### 3. Pseudo-classes
```css
/* Hover effect */
button:hover {
    background-color: #0056b3;
}

/* Focus state */
input:focus {
    outline: 2px solid blue;
}

/* First child */
li:first-child {
    font-weight: bold;
}

/* Last child */
li:last-child {
    border-bottom: none;
}

/* Nth child */
tr:nth-child(even) {
    background-color: #f2f2f2;
}

tr:nth-child(odd) {
    background-color: white;
}

/* Not selector */
p:not(.special) {
    color: gray;
}
```

### 4. Pseudo-elements
```css
/* Thêm nội dung trước phần tử */
h2::before {
    content: "★ ";
    color: gold;
}

/* Thêm nội dung sau phần tử */
h2::after {
    content: " ★";
    color: gold;
}

/* Dòng đầu tiên */
p::first-line {
    font-weight: bold;
}

/* Chữ cái đầu tiên */
p::first-letter {
    font-size: 2em;
    float: left;
}
```

### 5. Combinators

#### Descendant Selector
```css
/* Chọn tất cả p bên trong div */
div p {
    margin-bottom: 1rem;
}
```

#### Child Selector
```css
/* Chọn p là con trực tiếp của div */
div > p {
    font-weight: bold;
}
```

#### Adjacent Sibling
```css
/* Chọn p ngay sau h2 */
h2 + p {
    margin-top: 0;
}
```

#### General Sibling
```css
/* Chọn tất cả p sau h2 cùng cấp */
h2 ~ p {
    color: #666;
}
```

## Thuộc Tính Cơ Bản

### 1. Display
```css
/* Block element - chiếm toàn bộ chiều rộng */
.block {
    display: block;
}

/* Inline element - chỉ chiếm không gian cần thiết */
.inline {
    display: inline;
}

/* Inline-block - kết hợp cả hai */
.inline-block {
    display: inline-block;
}

/* Ẩn phần tử */
.hidden {
    display: none;
}
```

### 2. Position
```css
/* Static - vị trí mặc định */
.static {
    position: static;
}

/* Relative - tương đối so với vị trí ban đầu */
.relative {
    position: relative;
    top: 10px;
    left: 20px;
}

/* Absolute - tuyệt đối so với parent có position */
.absolute {
    position: absolute;
    top: 0;
    right: 0;
}

/* Fixed - cố định so với viewport */
.fixed {
    position: fixed;
    bottom: 20px;
    right: 20px;
}

/* Sticky - dính khi scroll */
.sticky {
    position: sticky;
    top: 0;
}
```

### 3. Float và Clear
```css
/* Float elements */
.float-left {
    float: left;
}

.float-right {
    float: right;
}

/* Clear float */
.clearfix::after {
    content: "";
    display: table;
    clear: both;
}
```

## Box Model

### Cấu Trúc Box Model
```
┌─────────────────────────────────────┐
│              MARGIN                 │
│  ┌───────────────────────────────┐  │
│  │           BORDER              │  │
│  │  ┌─────────────────────────┐  │  │
│  │  │        PADDING          │  │  │
│  │  │  ┌───────────────────┐  │  │  │
│  │  │  │     CONTENT       │  │  │  │
│  │  │  └───────────────────┘  │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

### Box Model Properties
```css
.box {
    /* Content size */
    width: 300px;
    height: 200px;
    
    /* Padding - khoảng cách từ content đến border */
    padding: 20px;                    /* Tất cả 4 phía */
    padding: 10px 20px;              /* Trên-dưới | Trái-phải */
    padding: 10px 15px 20px 25px;    /* Trên | Phải | Dưới | Trái */
    
    /* Border - đường viền */
    border: 2px solid #333;
    border-width: 2px;
    border-style: solid;
    border-color: #333;
    
    /* Margin - khoảng cách từ border ra ngoài */
    margin: 20px;
    margin: 10px auto;               /* Căn giữa theo chiều ngang */
    
    /* Box sizing */
    box-sizing: border-box;          /* Bao gồm padding và border trong width/height */
}
```

### Border Styles
```css
.borders {
    border-style: solid;    /* Đường liền */
    border-style: dashed;   /* Đường gạch ngang */
    border-style: dotted;   /* Đường chấm */
    border-style: double;   /* Đường đôi */
    border-style: groove;   /* Đường rãnh */
    border-style: ridge;    /* Đường nổi */
    border-style: inset;    /* Đường lõm */
    border-style: outset;   /* Đường nổi */
}

/* Border radius - bo góc */
.rounded {
    border-radius: 10px;              /* Tất cả góc */
    border-radius: 10px 20px;         /* Trên-trái, dưới-phải | Trên-phải, dưới-trái */
    border-radius: 10px 15px 20px 25px; /* Từng góc theo chiều kim đồng hồ */
}
```

## Colors và Backgrounds

### 1. Colors
```css
.colors {
    /* Named colors */
    color: red;
    color: blue;
    color: transparent;
    
    /* Hex colors */
    color: #ff0000;        /* Đỏ */
    color: #00ff00;        /* Xanh lá */
    color: #0000ff;        /* Xanh dương */
    color: #fff;           /* Trắng (viết tắt) */
    
    /* RGB */
    color: rgb(255, 0, 0);           /* Đỏ */
    color: rgba(255, 0, 0, 0.5);     /* Đỏ với độ trong suốt 50% */
    
    /* HSL */
    color: hsl(0, 100%, 50%);        /* Đỏ */
    color: hsla(0, 100%, 50%, 0.5);  /* Đỏ với độ trong suốt 50% */
}
```

### 2. Backgrounds
```css
.backgrounds {
    /* Background color */
    background-color: #f0f0f0;
    
    /* Background image */
    background-image: url('./assets/background.jpg');
    
    /* Background properties */
    background-repeat: no-repeat;     /* Không lặp lại */
    background-repeat: repeat-x;      /* Lặp theo chiều ngang */
    background-repeat: repeat-y;      /* Lặp theo chiều dọc */
    
    background-position: center;      /* Căn giữa */
    background-position: top left;    /* Góc trên trái */
    background-position: 50% 50%;     /* Tọa độ phần trăm */
    
    background-size: cover;           /* Phủ toàn bộ, có thể cắt */
    background-size: contain;         /* Vừa khít, không cắt */
    background-size: 100% 100%;       /* Kéo giãn đầy */
    
    background-attachment: fixed;     /* Cố định khi scroll */
    background-attachment: scroll;    /* Di chuyển khi scroll */
    
    /* Shorthand */
    background: #f0f0f0 url('./bg.jpg') no-repeat center/cover;
}
```

### 3. Gradients
```css
.gradients {
    /* Linear gradient */
    background: linear-gradient(to right, red, blue);
    background: linear-gradient(45deg, #ff0000, #0000ff);
    background: linear-gradient(to bottom, red 0%, yellow 50%, blue 100%);
    
    /* Radial gradient */
    background: radial-gradient(circle, red, blue);
    background: radial-gradient(ellipse at center, red 0%, blue 100%);
    
    /* Multiple backgrounds */
    background: 
        linear-gradient(45deg, rgba(255,0,0,0.5), rgba(0,0,255,0.5)),
        url('./pattern.png');
}
```

## Typography

### 1. Font Properties
```css
.typography {
    /* Font family */
    font-family: "Arial", "Helvetica", sans-serif;
    font-family: "Times New Roman", serif;
    font-family: "Courier New", monospace;
    
    /* Font size */
    font-size: 16px;          /* Pixels */
    font-size: 1.2em;         /* Relative to parent */
    font-size: 1.2rem;        /* Relative to root */
    font-size: 120%;          /* Percentage */
    
    /* Font weight */
    font-weight: normal;      /* 400 */
    font-weight: bold;        /* 700 */
    font-weight: 100;         /* Thin */
    font-weight: 900;         /* Black */
    
    /* Font style */
    font-style: normal;
    font-style: italic;
    font-style: oblique;
    
    /* Font variant */
    font-variant: normal;
    font-variant: small-caps;
}
```

### 2. Text Properties
```css
.text-properties {
    /* Text alignment */
    text-align: left;
    text-align: center;
    text-align: right;
    text-align: justify;
    
    /* Text decoration */
    text-decoration: none;
    text-decoration: underline;
    text-decoration: overline;
    text-decoration: line-through;
    
    /* Text transform */
    text-transform: none;
    text-transform: uppercase;        /* CHỮ HOA */
    text-transform: lowercase;        /* chữ thường */
    text-transform: capitalize;       /* Chữ Cái Đầu Hoa */
    
    /* Line height */
    line-height: 1.5;               /* 1.5 lần font-size */
    line-height: 24px;              /* Pixel cố định */
    
    /* Letter spacing */
    letter-spacing: 0.1em;          /* Khoảng cách giữa các chữ */
    
    /* Word spacing */
    word-spacing: 0.2em;            /* Khoảng cách giữa các từ */
    
    /* Text indent */
    text-indent: 2em;               /* Thụt đầu dòng */
    
    /* White space */
    white-space: normal;            /* Mặc định */
    white-space: nowrap;            /* Không xuống dòng */
    white-space: pre;               /* Giữ nguyên format */
    white-space: pre-wrap;          /* Giữ format + wrap */
}
```

### 3. Text Overflow
```css
.text-overflow {
    /* Cắt text với ellipsis (...) */
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    
    /* Giới hạn số dòng (Webkit only) */
    display: -webkit-box;
    -webkit-line-clamp: 3;
    -webkit-box-orient: vertical;
    overflow: hidden;
}
```

## CSS Variables

### 1. Khai Báo Variables
```css
:root {
    /* Colors */
    --primary-color: #007bff;
    --secondary-color: #6c757d;
    --success-color: #28a745;
    --danger-color: #dc3545;
    
    /* Fonts */
    --font-family: "Arial", sans-serif;
    --font-size-base: 16px;
    --font-size-large: 1.25rem;
    
    /* Spacing */
    --spacing-small: 8px;
    --spacing-medium: 16px;
    --spacing-large: 32px;
    
    /* Breakpoints */
    --breakpoint-mobile: 768px;
    --breakpoint-tablet: 1024px;
}
```

### 2. Sử Dụng Variables
```css
.button {
    background-color: var(--primary-color);
    color: white;
    padding: var(--spacing-small) var(--spacing-medium);
    font-family: var(--font-family);
    font-size: var(--font-size-base);
}

/* Fallback value */
.text {
    color: var(--text-color, #333);  /* Nếu --text-color không tồn tại, dùng #333 */
}
```

### 3. Dynamic Variables với JavaScript
```css
.theme-dark {
    --primary-color: #0d6efd;
    --background-color: #212529;
    --text-color: #ffffff;
}

.theme-light {
    --primary-color: #007bff;
    --background-color: #ffffff;
    --text-color: #333333;
}
```

## Kết Luận

CSS cơ bản bao gồm các khái niệm nền tảng như selectors, box model, colors, typography và variables. Việc nắm vững những kiến thức này sẽ giúp bạn tạo ra các giao diện web đẹp và chuyên nghiệp.

Tiếp theo, hãy tìm hiểu về CSS Layout để học cách sắp xếp và bố trí các phần tử trên trang web một cách hiệu quả.
