# Portfolio HTML & CSS - Hướng Dẫn Dự Án

## Giới Thiệu Dự Án

Đây là dự án portfolio cá nhân được xây dựng hoàn toàn bằng **HTML và CSS thuần**, không sử dụng framework hay thư viện JavaScript. Dự án tập trung vào việc học và thực hành các kỹ thuật front-end cơ bản nhưng hiệu quả.

## Cấu Trúc Thư Mục

```
port-folio/
├── index.html                 # File HTML chính
├── assets/                    # Thư mục chứa tài nguyên
│   ├── icons/                 # Icons công nghệ (SVG)
│   │   ├── C.svg
│   │   ├── JS.svg
│   │   ├── css.svg
│   │   ├── html.svg
│   │   ├── react.svg
│   │   └── ...
│   ├── avatar.png             # Ảnh đại diện
│   ├── rocket-icon.svg        # Icon rocket cho animation
│   ├── laptop-icon.svg        # Icon laptop cho animation
│   ├── project.webp           # Hình ảnh dự án 1
│   ├── project2.png           # Hình ảnh dự án 2
│   ├── project3.jpeg          # Hình ảnh dự án 3
│   ├── project4.webp          # Hình ảnh dự án 4
│   ├── project5.png           # Hình ảnh dự án 5
│   ├── project6.jpg           # Hình ảnh dự án 6
│   ├── cat1.jpeg              # Hình nền decorative
│   ├── cat2.jpeg              # Hình nền hover effect
│   ├── cat3.jpeg              # Hình nền decorative
│   └── DoanQuangMinh-CV-2025_en.pdf  # File CV
├── styles/                    # Thư mục CSS
│   ├── main.css              # File CSS chính (import tất cả)
│   ├── base.css              # CSS reset và base styles
│   ├── root.css              # CSS variables và colors
│   ├── theme.css             # CSS reset (Meyer's reset)
│   ├── animations.css        # Animations và keyframes
│   ├── responsive.css        # Media queries responsive
│   └── sections/             # CSS cho từng section
│       ├── header.css        # Styles cho header
│       ├── aboutMe.css       # Styles cho phần giới thiệu
│       ├── skills.css        # Styles cho phần kỹ năng
│       ├── projects.css      # Styles cho phần dự án
│       └── footer.css        # Styles cho footer
├── HTML-theory.md            # Lý thuyết HTML thuần
├── CSS-basics.md             # CSS cơ bản
├── CSS-layout.md             # CSS Layout, Flexbox, Grid
├── CSS-advanced.md           # CSS nâng cao
└── README.md                 # File hướng dẫn này
```

## Cấu Trúc HTML

### 1. Document Structure
```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <!-- Meta tags cơ bản -->
    <!-- Font imports -->
    <!-- CSS links -->
    <!-- Favicon -->
</head>
<body>
    <header><!-- Thông tin cá nhân --></header>
    <main>
        <section class="aboutMe__section"><!-- Giới thiệu --></section>
        <section class="skills__section"><!-- Kỹ năng --></section>
        <section class="project__section"><!-- Dự án --></section>
    </main>
    <footer><!-- Bản quyền --></footer>
</body>
</html>
```

### 2. Semantic HTML5
- Sử dụng các thẻ semantic: `<header>`, `<main>`, `<section>`, `<footer>`
- Cấu trúc heading đúng thứ tự: h1 → h2 → h3
- Alt text cho tất cả hình ảnh
- Accessibility attributes

## Cấu Trúc CSS

### 1. CSS Architecture
Dự án sử dụng kiến trúc CSS modular:

- **main.css**: Import tất cả các file CSS khác
- **base.css**: Reset CSS, container, utilities
- **root.css**: CSS variables (colors, fonts, spacing)
- **theme.css**: Meyer's CSS reset
- **animations.css**: Keyframes và animations
- **responsive.css**: Media queries cho responsive
- **sections/**: CSS riêng cho từng phần của trang

### 2. CSS Methodology
- **BEM-inspired**: Naming convention rõ ràng
- **CSS Variables**: Sử dụng custom properties cho colors, spacing
- **Mobile-first**: Responsive design từ mobile lên desktop
- **Performance**: Tối ưu selectors và animations

### 3. Key Features

#### Grid Layout
```css
.skill__grid_container {
    display: grid;
    grid-template-columns: repeat(3, minmax(100px, 1fr));
    grid-template-rows: repeat(2, 320px);
    gap: 12px;
}
```

#### Flexbox Layout
```css
.header__container {
    display: flex;
    gap: 40px;
}
```

#### CSS Animations
```css
@keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-40px); }
}

@keyframes move-left {
    to { transform: translateX(calc(-100% - 12px)); }
}
```

## Tính Năng Chính

### 1. Header Section
- **Layout**: Flexbox layout với 2 cột
- **Avatar**: Background image với border-radius và box-shadow
- **Badge system**: Các thẻ kỹ năng với styling đẹp mắt
- **Responsive**: Chuyển thành layout dọc trên mobile

### 2. About Me Section
- **Floating animations**: Rocket và laptop icons
- **Glassmorphism effect**: Background với độ trong suốt
- **CTA buttons**: Primary và outline button styles
- **Positioning**: Relative/absolute positioning cho animations

### 3. Skills Section
- **CSS Grid**: 3x2 grid layout phức tạp
- **Animated icons**: Infinite scrolling animation cho tech stack
- **Grid spanning**: Các items chiếm nhiều cột/hàng
- **Decorative images**: Background images với hover effects

### 4. Projects Section
- **Card layout**: Grid với auto-fit và minmax
- **Hover effects**: Transform và box-shadow transitions
- **Image optimization**: Object-fit và aspect-ratio
- **External links**: Liên kết đến GitHub repositories

### 5. Responsive Design
- **Breakpoints**: 1536px, 1440px, 1280px, 768px, 640px
- **Grid adaptation**: Grid columns thay đổi theo screen size
- **Typography scaling**: Font-size responsive
- **Layout restructuring**: Flexbox direction changes

## CSS Techniques Sử Dụng

### 1. Modern CSS Features
- **CSS Grid**: Layout 2D phức tạp
- **Flexbox**: Layout 1D và alignment
- **CSS Variables**: Custom properties cho theming
- **CSS Functions**: calc(), min(), max(), clamp()

### 2. Advanced Selectors
- **Pseudo-classes**: :nth-child(), :hover, :focus
- **Pseudo-elements**: ::before, ::after
- **Attribute selectors**: [href^="https"]
- **Combinators**: Child, sibling selectors

### 3. Animations & Transitions
- **Keyframe animations**: Floating, scrolling effects
- **CSS transitions**: Hover states, smooth interactions
- **Transform**: Translate, scale, rotate
- **Performance**: GPU-accelerated properties

### 4. Responsive Techniques
- **Mobile-first**: Min-width media queries
- **Fluid typography**: Viewport units
- **Flexible grids**: Auto-fit, minmax
- **Container queries**: Modern responsive patterns

## Performance Optimizations

### 1. CSS Performance
- **Efficient selectors**: Tránh universal và complex selectors
- **CSS organization**: Modular architecture
- **Critical CSS**: Inline critical styles
- **Font loading**: Font-display: swap

### 2. Image Optimization
- **Modern formats**: WebP, SVG cho icons
- **Lazy loading**: Loading="lazy" attribute
- **Responsive images**: Srcset và sizes
- **Compression**: Tối ưu kích thước file

### 3. Code Organization
- **Separation of concerns**: HTML structure, CSS presentation
- **Maintainable code**: Clear naming, comments
- **Scalable architecture**: Modular CSS structure
- **Version control**: Git-friendly file structure

## Browser Support

### Supported Browsers
- **Chrome**: 90+
- **Firefox**: 88+
- **Safari**: 14+
- **Edge**: 90+

### Fallbacks
- **CSS Grid**: Flexbox fallback cho older browsers
- **CSS Variables**: Static values fallback
- **Modern CSS**: Progressive enhancement

## Development Workflow

### 1. File Organization
1. **HTML**: Semantic structure trước
2. **CSS**: Base styles → Layout → Components → Responsive
3. **Assets**: Optimize images và icons
4. **Testing**: Cross-browser và responsive testing

### 2. Best Practices
- **Semantic HTML**: Accessibility-first approach
- **CSS methodology**: Consistent naming convention
- **Performance**: Optimize cho loading speed
- **Maintainability**: Clean, documented code

## Học Tập và Tham Khảo

### 1. Tài Liệu Lý Thuyết
- **HTML-theory.md**: Lý thuyết HTML thuần chi tiết
- **CSS-basics.md**: CSS cơ bản và selectors
- **CSS-layout.md**: Flexbox, Grid và positioning
- **CSS-advanced.md**: Animations, transitions, advanced techniques

### 2. Tài Nguyên Học Tập
- **MDN Web Docs**: Tài liệu chính thức
- **CSS-Tricks**: Tutorials và examples
- **Can I Use**: Browser compatibility
- **CodePen**: Thực hành và inspiration

## Deployment

### 1. Static Hosting
- **GitHub Pages**: Free hosting cho static sites
- **Netlify**: Continuous deployment
- **Vercel**: Modern static hosting
- **Surge.sh**: Simple deployment

### 2. Optimization
- **Minification**: CSS và HTML minification
- **Compression**: Gzip compression
- **CDN**: Content delivery network
- **Caching**: Browser caching strategies

## Kết Luận

Dự án này là một ví dụ hoàn chỉnh về việc xây dựng portfolio hiện đại chỉ với HTML và CSS thuần. Nó thể hiện các kỹ thuật front-end quan trọng như responsive design, CSS Grid, Flexbox, animations và performance optimization.

Dự án phù hợp cho:
- **Học viên**: Học HTML/CSS từ cơ bản đến nâng cao
- **Developer**: Tham khảo best practices và techniques
- **Portfolio**: Template cho portfolio cá nhân

---

**Tác giả**: Doan Minh  
**Email**: doanmihh1533@gmail.com  
**Năm**: 2025
