# CSS Nâng Cao - Animations, Transitions và Techniques

## Mục Lục
1. [CSS Transitions](#css-transitions)
2. [CSS Animations](#css-animations)
3. [CSS Transforms](#css-transforms)
4. [Pseudo-classes và Pseudo-elements Nâng Cao](#pseudo-classes-và-pseudo-elements-nâng-cao)
5. [CSS Functions](#css-functions)
6. [Advanced Selectors](#advanced-selectors)
7. [CSS Architecture](#css-architecture)
8. [Performance Optimization](#performance-optimization)

## CSS Transitions

### 1. Transition Cơ Bản
```css
.button {
    background-color: #007bff;
    color: white;
    padding: 12px 24px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    
    /* Transition cho tất cả thuộc tính */
    transition: all 0.3s ease;
    
    /* Hoặc transition cho từng thuộc tính cụ thể */
    transition: background-color 0.3s ease, transform 0.2s ease;
}

.button:hover {
    background-color: #0056b3;
    transform: translateY(-2px);
}
```

### 2. Transition Properties
```css
.element {
    /* transition-property: thuộc tính nào sẽ có transition */
    transition-property: width, height, background-color;
    transition-property: all;                    /* Tất cả thuộc tính */
    
    /* transition-duration: thời gian transition */
    transition-duration: 0.3s;                  /* 300ms */
    transition-duration: 300ms;                 /* Tương đương */
    
    /* transition-timing-function: easing function */
    transition-timing-function: ease;           /* Mặc định */
    transition-timing-function: linear;         /* Đều */
    transition-timing-function: ease-in;        /* Chậm -> nhanh */
    transition-timing-function: ease-out;       /* Nhanh -> chậm */
    transition-timing-function: ease-in-out;    /* Chậm -> nhanh -> chậm */
    
    /* Custom cubic-bezier */
    transition-timing-function: cubic-bezier(0.25, 0.1, 0.25, 1);
    
    /* transition-delay: độ trễ trước khi bắt đầu */
    transition-delay: 0.1s;
    
    /* Shorthand */
    transition: property duration timing-function delay;
    transition: background-color 0.3s ease 0.1s;
}
```

### 3. Transition Examples
```css
/* Card hover effect */
.card {
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    transform: translateY(0);
    transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
}

.card:hover {
    box-shadow: 0 8px 25px rgba(0,0,0,0.15);
    transform: translateY(-5px);
}

/* Menu slide effect */
.menu {
    height: 0;
    overflow: hidden;
    transition: height 0.3s ease;
}

.menu.open {
    height: 200px;
}

/* Loading spinner */
.spinner {
    width: 40px;
    height: 40px;
    border: 4px solid #f3f3f3;
    border-top: 4px solid #3498db;
    border-radius: 50%;
    transition: transform 0.1s linear;
}

.spinner.spinning {
    animation: spin 1s linear infinite;
}
```

## CSS Animations

### 1. Keyframes
```css
/* Định nghĩa keyframe */
@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* Keyframe với nhiều bước */
@keyframes bounce {
    0% {
        transform: translateY(0);
    }
    25% {
        transform: translateY(-10px);
    }
    50% {
        transform: translateY(0);
    }
    75% {
        transform: translateY(-5px);
    }
    100% {
        transform: translateY(0);
    }
}

/* Keyframe phức tạp */
@keyframes pulse {
    0%, 100% {
        transform: scale(1);
        opacity: 1;
    }
    50% {
        transform: scale(1.1);
        opacity: 0.8;
    }
}
```

### 2. Animation Properties
```css
.animated-element {
    /* animation-name: tên keyframe */
    animation-name: fadeIn;
    
    /* animation-duration: thời gian animation */
    animation-duration: 1s;
    
    /* animation-timing-function: easing */
    animation-timing-function: ease-in-out;
    
    /* animation-delay: độ trễ */
    animation-delay: 0.5s;
    
    /* animation-iteration-count: số lần lặp */
    animation-iteration-count: 1;           /* 1 lần */
    animation-iteration-count: infinite;    /* Vô hạn */
    animation-iteration-count: 3;           /* 3 lần */
    
    /* animation-direction: hướng animation */
    animation-direction: normal;            /* Bình thường */
    animation-direction: reverse;           /* Ngược lại */
    animation-direction: alternate;         /* Qua lại */
    animation-direction: alternate-reverse; /* Qua lại ngược */
    
    /* animation-fill-mode: trạng thái trước/sau animation */
    animation-fill-mode: none;              /* Mặc định */
    animation-fill-mode: forwards;          /* Giữ trạng thái cuối */
    animation-fill-mode: backwards;         /* Áp dụng trạng thái đầu */
    animation-fill-mode: both;              /* Cả hai */
    
    /* animation-play-state: điều khiển animation */
    animation-play-state: running;          /* Đang chạy */
    animation-play-state: paused;           /* Tạm dừng */
    
    /* Shorthand */
    animation: name duration timing-function delay iteration-count direction fill-mode;
    animation: fadeIn 1s ease-in-out 0.5s infinite alternate forwards;
}
```

### 3. Animation Examples
```css
/* Loading dots */
@keyframes loading-dots {
    0%, 20% {
        transform: scale(1);
        opacity: 1;
    }
    50% {
        transform: scale(1.5);
        opacity: 0.7;
    }
    100% {
        transform: scale(1);
        opacity: 1;
    }
}

.loading-dot {
    width: 10px;
    height: 10px;
    background: #3498db;
    border-radius: 50%;
    display: inline-block;
    margin: 0 2px;
    animation: loading-dots 1.4s infinite ease-in-out;
}

.loading-dot:nth-child(1) { animation-delay: 0s; }
.loading-dot:nth-child(2) { animation-delay: 0.2s; }
.loading-dot:nth-child(3) { animation-delay: 0.4s; }

/* Floating animation */
@keyframes float {
    0%, 100% {
        transform: translateY(0);
    }
    50% {
        transform: translateY(-20px);
    }
}

.floating-element {
    animation: float 3s ease-in-out infinite;
}

/* Text typing effect */
@keyframes typing {
    from {
        width: 0;
    }
    to {
        width: 100%;
    }
}

@keyframes blink-caret {
    from, to {
        border-color: transparent;
    }
    50% {
        border-color: orange;
    }
}

.typewriter {
    overflow: hidden;
    border-right: 2px solid orange;
    white-space: nowrap;
    margin: 0 auto;
    animation: typing 3.5s steps(40, end), blink-caret 0.75s step-end infinite;
}
```

## CSS Transforms

### 1. 2D Transforms
```css
.transform-2d {
    /* Translate - di chuyển */
    transform: translateX(50px);        /* Di chuyển ngang */
    transform: translateY(30px);        /* Di chuyển dọc */
    transform: translate(50px, 30px);   /* Di chuyển cả hai */
    
    /* Scale - phóng to/thu nhỏ */
    transform: scaleX(1.5);             /* Phóng to ngang */
    transform: scaleY(0.8);             /* Thu nhỏ dọc */
    transform: scale(1.2);              /* Phóng to đều */
    transform: scale(1.5, 0.8);         /* Phóng to ngang, thu nhỏ dọc */
    
    /* Rotate - xoay */
    transform: rotate(45deg);           /* Xoay 45 độ */
    transform: rotate(-90deg);          /* Xoay ngược 90 độ */
    
    /* Skew - nghiêng */
    transform: skewX(20deg);            /* Nghiêng ngang */
    transform: skewY(10deg);            /* Nghiêng dọc */
    transform: skew(20deg, 10deg);      /* Nghiêng cả hai */
    
    /* Kết hợp nhiều transform */
    transform: translate(50px, 30px) rotate(45deg) scale(1.2);
}
```

### 2. 3D Transforms
```css
.transform-3d {
    /* Perspective - tạo không gian 3D */
    perspective: 1000px;
    
    /* 3D Translate */
    transform: translateZ(50px);                    /* Di chuyển theo trục Z */
    transform: translate3d(50px, 30px, 20px);      /* Di chuyển 3D */
    
    /* 3D Rotate */
    transform: rotateX(45deg);                      /* Xoay quanh trục X */
    transform: rotateY(60deg);                      /* Xoay quanh trục Y */
    transform: rotateZ(30deg);                      /* Xoay quanh trục Z */
    transform: rotate3d(1, 1, 0, 45deg);          /* Xoay quanh vector tùy chỉnh */
    
    /* 3D Scale */
    transform: scaleZ(2);                           /* Phóng to theo trục Z */
    transform: scale3d(1.2, 1.5, 2);              /* Phóng to 3D */
    
    /* Transform style */
    transform-style: preserve-3d;                   /* Giữ không gian 3D cho children */
    transform-style: flat;                          /* Flatten children */
}
```

### 3. Transform Origin
```css
.transform-origin {
    /* Transform origin - điểm gốc transform */
    transform-origin: center;                       /* Mặc định */
    transform-origin: top left;                     /* Góc trên trái */
    transform-origin: bottom right;                 /* Góc dưới phải */
    transform-origin: 50% 50%;                      /* Tọa độ phần trăm */
    transform-origin: 20px 30px;                    /* Tọa độ pixel */
    transform-origin: 50% 50% 100px;               /* 3D origin */
}

/* Ví dụ card flip */
.card-container {
    perspective: 1000px;
    width: 300px;
    height: 200px;
}

.card {
    width: 100%;
    height: 100%;
    position: relative;
    transform-style: preserve-3d;
    transition: transform 0.6s;
}

.card:hover {
    transform: rotateY(180deg);
}

.card-front,
.card-back {
    position: absolute;
    width: 100%;
    height: 100%;
    backface-visibility: hidden;
    border-radius: 8px;
}

.card-back {
    transform: rotateY(180deg);
}
```

## Pseudo-classes và Pseudo-elements Nâng Cao

### 1. Structural Pseudo-classes
```css
/* nth-child patterns */
li:nth-child(odd) { background: #f0f0f0; }        /* Lẻ */
li:nth-child(even) { background: white; }          /* Chẵn */
li:nth-child(3n) { color: red; }                  /* Mỗi 3 phần tử */
li:nth-child(3n+1) { color: blue; }               /* 1, 4, 7, 10... */
li:nth-child(-n+3) { font-weight: bold; }         /* 3 phần tử đầu */

/* nth-of-type */
p:nth-of-type(2) { font-size: 1.2em; }           /* Thẻ p thứ 2 */
img:nth-of-type(odd) { float: left; }             /* Hình lẻ float trái */

/* Other structural */
:first-child { margin-top: 0; }                   /* Con đầu tiên */
:last-child { margin-bottom: 0; }                 /* Con cuối cùng */
:only-child { text-align: center; }               /* Con duy nhất */
:empty { display: none; }                         /* Phần tử rỗng */
```

### 2. Form Pseudo-classes
```css
/* Input states */
input:focus { outline: 2px solid blue; }
input:valid { border-color: green; }
input:invalid { border-color: red; }
input:required { background: #fffacd; }
input:optional { background: white; }
input:disabled { opacity: 0.5; }
input:enabled { cursor: pointer; }
input:checked + label { font-weight: bold; }

/* Placeholder */
input::placeholder {
    color: #999;
    font-style: italic;
}
```

### 3. Advanced Pseudo-elements
```css
/* Selection styling */
::selection {
    background: #007bff;
    color: white;
}

/* First letter drop cap */
p::first-letter {
    font-size: 3em;
    float: left;
    line-height: 1;
    margin-right: 0.1em;
}

/* Custom list markers */
li::marker {
    content: "→ ";
    color: #007bff;
    font-weight: bold;
}

/* Tooltip với pseudo-elements */
.tooltip {
    position: relative;
    cursor: help;
}

.tooltip::before {
    content: attr(data-tooltip);
    position: absolute;
    bottom: 100%;
    left: 50%;
    transform: translateX(-50%);
    background: #333;
    color: white;
    padding: 8px 12px;
    border-radius: 4px;
    white-space: nowrap;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.3s;
}

.tooltip::after {
    content: "";
    position: absolute;
    bottom: 100%;
    left: 50%;
    transform: translateX(-50%);
    border: 5px solid transparent;
    border-top-color: #333;
    opacity: 0;
    transition: opacity 0.3s;
}

.tooltip:hover::before,
.tooltip:hover::after {
    opacity: 1;
}
```

## CSS Functions

### 1. Calc() Function
```css
.calc-examples {
    /* Tính toán kích thước */
    width: calc(100% - 40px);                      /* Trừ padding */
    height: calc(100vh - 60px);                    /* Trừ header height */
    margin: calc(1rem + 5px);                      /* Cộng units khác nhau */
    
    /* Responsive font size */
    font-size: calc(16px + 1vw);                   /* Responsive typography */
    
    /* Grid với calc */
    width: calc(33.333% - 20px);                   /* 3 columns với gap */
}
```

### 2. Min(), Max(), Clamp()
```css
.minmax-examples {
    /* Min - chọn giá trị nhỏ nhất */
    width: min(90%, 1200px);                       /* Không quá 90% hoặc 1200px */
    
    /* Max - chọn giá trị lớn nhất */
    font-size: max(16px, 1rem);                    /* Ít nhất 16px */
    
    /* Clamp - giới hạn trong khoảng */
    font-size: clamp(16px, 4vw, 24px);            /* 16px ≤ size ≤ 24px */
    width: clamp(300px, 50%, 800px);               /* Responsive width */
}
```

### 3. CSS Custom Properties (Variables)
```css
:root {
    /* Color system */
    --primary-hue: 210;
    --primary-saturation: 100%;
    --primary-lightness: 50%;
    --primary: hsl(var(--primary-hue), var(--primary-saturation), var(--primary-lightness));
    
    /* Spacing scale */
    --space-xs: 0.25rem;
    --space-sm: 0.5rem;
    --space-md: 1rem;
    --space-lg: 2rem;
    --space-xl: 4rem;
    
    /* Typography scale */
    --font-size-xs: 0.75rem;
    --font-size-sm: 0.875rem;
    --font-size-base: 1rem;
    --font-size-lg: 1.125rem;
    --font-size-xl: 1.25rem;
}

/* Theme switching */
[data-theme="dark"] {
    --bg-color: #1a1a1a;
    --text-color: #ffffff;
    --border-color: #333333;
}

[data-theme="light"] {
    --bg-color: #ffffff;
    --text-color: #333333;
    --border-color: #e0e0e0;
}

.themed-component {
    background: var(--bg-color);
    color: var(--text-color);
    border: 1px solid var(--border-color);
}
```

## Advanced Selectors

### 1. Attribute Selectors Advanced
```css
/* Starts with */
a[href^="https://"] { color: green; }              /* HTTPS links */
a[href^="mailto:"] { color: blue; }                /* Email links */

/* Ends with */
a[href$=".pdf"] { background: url(pdf-icon.png); } /* PDF files */
a[href$=".zip"] { background: url(zip-icon.png); } /* ZIP files */

/* Contains */
img[alt*="icon"] { width: 24px; height: 24px; }    /* Icons */

/* Word match */
div[class~="highlight"] { background: yellow; }     /* Class contains "highlight" */

/* Language attribute */
p[lang|="en"] { font-family: "Arial", sans-serif; } /* English variants */
```

### 2. Complex Selectors
```css
/* Multiple conditions */
input[type="text"]:focus:valid {
    border-color: green;
    box-shadow: 0 0 5px rgba(0,255,0,0.3);
}

/* Negation with multiple selectors */
button:not(.disabled):not([aria-disabled="true"]) {
    cursor: pointer;
}

/* Complex combinators */
.card:hover .card-title + .card-description {
    opacity: 1;
    transform: translateY(0);
}
```

## CSS Architecture

### 1. BEM Methodology
```css
/* Block */
.card {
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

/* Element */
.card__header {
    padding: 1rem;
    border-bottom: 1px solid #eee;
}

.card__title {
    font-size: 1.25rem;
    font-weight: 600;
    margin: 0;
}

.card__body {
    padding: 1rem;
}

/* Modifier */
.card--featured {
    border: 2px solid #007bff;
}

.card--large {
    min-height: 300px;
}

.card__title--centered {
    text-align: center;
}
```

### 2. Utility Classes
```css
/* Spacing utilities */
.m-0 { margin: 0; }
.m-1 { margin: 0.25rem; }
.m-2 { margin: 0.5rem; }
.m-3 { margin: 1rem; }
.m-4 { margin: 1.5rem; }

.p-0 { padding: 0; }
.p-1 { padding: 0.25rem; }
.p-2 { padding: 0.5rem; }
.p-3 { padding: 1rem; }
.p-4 { padding: 1.5rem; }

/* Display utilities */
.d-none { display: none; }
.d-block { display: block; }
.d-flex { display: flex; }
.d-grid { display: grid; }

/* Flexbox utilities */
.justify-center { justify-content: center; }
.justify-between { justify-content: space-between; }
.items-center { align-items: center; }
.flex-1 { flex: 1; }

/* Text utilities */
.text-center { text-align: center; }
.text-left { text-align: left; }
.text-right { text-align: right; }
.font-bold { font-weight: bold; }
.text-sm { font-size: 0.875rem; }
.text-lg { font-size: 1.125rem; }
```

## Performance Optimization

### 1. CSS Performance Tips
```css
/* Efficient selectors */
.good-selector { }                    /* Class selector - fast */
#good-id { }                         /* ID selector - fast */

/* Avoid */
div > p + span { }                   /* Complex selector - slow */
* { }                                /* Universal selector - slow */
[attribute="value"] { }              /* Attribute selector - slower */

/* Use transform instead of changing layout properties */
.animate-good {
    transform: translateX(100px);     /* GPU accelerated */
}

.animate-bad {
    left: 100px;                     /* Causes layout recalculation */
}

/* Will-change hint */
.will-animate {
    will-change: transform, opacity;  /* Hint browser for optimization */
}

.will-animate.animating {
    transform: scale(1.1);
    opacity: 0.8;
}

.will-animate.animation-done {
    will-change: auto;               /* Remove hint when done */
}
```

### 2. Critical CSS
```css
/* Above-the-fold styles */
.header,
.hero,
.navigation {
    /* Critical styles loaded inline */
}

/* Non-critical styles loaded separately */
@media print {
    /* Print styles */
}

/* Preload important fonts */
@font-face {
    font-family: 'ImportantFont';
    src: url('font.woff2') format('woff2');
    font-display: swap;              /* Improve loading performance */
}
```

## Kết Luận

CSS nâng cao cung cấp các công cụ mạnh mẽ để tạo ra những hiệu ứng tương tác phong phú và giao diện người dùng chuyên nghiệp. Việc nắm vững animations, transitions, transforms và các techniques nâng cao sẽ giúp bạn tạo ra những trải nghiệm web ấn tượng và hiệu quả.
