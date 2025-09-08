# Lý Thuyết HTML Thuần - Hướng Dẫn Chi Tiết

## Mục Lục
1. [Giới Thiệu HTML](#giới-thiệu-html)
2. [Cấu Trúc Cơ Bản](#cấu-trúc-cơ-bản)
3. [Các Thẻ HTML Cơ Bản](#các-thẻ-html-cơ-bản)
4. [Thuộc Tính HTML](#thuộc-tính-html)
5. [Thẻ Semantic HTML5](#thẻ-semantic-html5)
6. [Form và Input](#form-và-input)
7. [Metadata và SEO](#metadata-và-seo)
8. [Best Practices](#best-practices)

## Giới Thiệu HTML

**HTML (HyperText Markup Language)** là ngôn ngữ đánh dấu tiêu chuẩn để tạo các trang web. HTML mô tả cấu trúc của trang web bằng cách sử dụng các thẻ (tags).

### Đặc Điểm Chính:
- **Ngôn ngữ đánh dấu**: Không phải ngôn ngữ lập trình
- **Cấu trúc**: Định nghĩa cấu trúc và nội dung trang web
- **Semantic**: HTML5 cung cấp ý nghĩa cho nội dung
- **Accessibility**: Hỗ trợ khả năng tiếp cận cho người khuyết tật

## Cấu Trúc Cơ Bản

### Document Type Declaration
```html
<!DOCTYPE html>
```
- Khai báo loại tài liệu HTML5
- Phải đặt ở dòng đầu tiên
- Giúp trình duyệt hiển thị đúng cách

### Cấu Trúc HTML Cơ Bản
```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tiêu đề trang</title>
</head>
<body>
    <!-- Nội dung trang web -->
</body>
</html>
```

### Giải Thích Các Phần:
- **`<html>`**: Thẻ gốc chứa toàn bộ trang web
- **`<head>`**: Chứa metadata, không hiển thị trên trang
- **`<body>`**: Chứa nội dung hiển thị trên trang

## Các Thẻ HTML Cơ Bản

### 1. Thẻ Tiêu Đề (Headings)
```html
<h1>Tiêu đề cấp 1 - Quan trọng nhất</h1>
<h2>Tiêu đề cấp 2</h2>
<h3>Tiêu đề cấp 3</h3>
<h4>Tiêu đề cấp 4</h4>
<h5>Tiêu đề cấp 5</h5>
<h6>Tiêu đề cấp 6 - Ít quan trọng nhất</h6>
```

**Lưu ý quan trọng:**
- Chỉ nên có một thẻ `<h1>` trên mỗi trang
- Sử dụng theo thứ tự từ h1 → h6
- Quan trọng cho SEO và accessibility

### 2. Thẻ Đoạn Văn và Văn Bản
```html
<p>Đây là một đoạn văn bản.</p>
<br> <!-- Xuống dòng -->
<hr> <!-- Đường kẻ ngang -->
<strong>Văn bản in đậm (quan trọng)</strong>
<em>Văn bản in nghiêng (nhấn mạnh)</em>
<b>Văn bản in đậm (chỉ hiển thị)</b>
<i>Văn bản in nghiêng (chỉ hiển thị)</i>
<u>Văn bản gạch chân</u>
<mark>Văn bản được đánh dấu</mark>
<small>Văn bản nhỏ</small>
<del>Văn bản bị xóa</del>
<ins>Văn bản được chèn</ins>
<sub>Chỉ số dưới</sub>
<sup>Chỉ số trên</sup>
```

### 3. Thẻ Liên Kết
```html
<!-- Liên kết cơ bản -->
<a href="https://example.com">Liên kết đến trang web khác</a>

<!-- Liên kết trong cùng trang -->
<a href="#section1">Đi đến phần 1</a>

<!-- Liên kết email -->
<a href="mailto:example@email.com">Gửi email</a>

<!-- Liên kết điện thoại -->
<a href="tel:+84123456789">Gọi điện thoại</a>

<!-- Mở trong tab mới -->
<a href="https://example.com" target="_blank" rel="noopener noreferrer">
    Mở trong tab mới
</a>

<!-- Tải file -->
<a href="./assets/CV_Resume.pdf" download>Tải CV</a>
```

### 4. Thẻ Hình Ảnh
```html
<!-- Hình ảnh cơ bản -->
<img src="./assets/avatar.png" alt="Ảnh đại diện">

<!-- Hình ảnh với kích thước -->
<img src="./assets/avatar.png" alt="Ảnh đại diện" width="300" height="200">

<!-- Hình ảnh responsive -->
<img src="./assets/avatar.png" alt="Ảnh đại diện" style="max-width: 100%; height: auto;">
```

**Thuộc tính quan trọng:**
- **`src`**: Đường dẫn đến file hình ảnh
- **`alt`**: Mô tả hình ảnh (quan trọng cho accessibility)
- **`width`, `height`**: Kích thước hình ảnh
- **`loading="lazy"`**: Tải hình ảnh khi cần thiết

### 5. Thẻ Danh Sách
```html
<!-- Danh sách có thứ tự -->
<ol>
    <li>Mục thứ nhất</li>
    <li>Mục thứ hai</li>
    <li>Mục thứ ba</li>
</ol>

<!-- Danh sách không có thứ tự -->
<ul>
    <li>Mục đầu tiên</li>
    <li>Mục thứ hai</li>
    <li>Mục thứ ba</li>
</ul>

<!-- Danh sách mô tả -->
<dl>
    <dt>HTML</dt>
    <dd>Ngôn ngữ đánh dấu siêu văn bản</dd>
    <dt>CSS</dt>
    <dd>Ngôn ngữ định dạng trang web</dd>
</dl>
```

### 6. Thẻ Bảng
```html
<table>
    <thead>
        <tr>
            <th>Tên</th>
            <th>Tuổi</th>
            <th>Nghề nghiệp</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Nguyễn Văn A</td>
            <td>25</td>
            <td>Lập trình viên</td>
        </tr>
        <tr>
            <td>Trần Thị B</td>
            <td>30</td>
            <td>Thiết kế</td>
        </tr>
    </tbody>
</table>
```

## Thuộc Tính HTML

### Thuộc Tính Toàn Cục (Global Attributes)
```html
<!-- ID - Định danh duy nhất -->
<div id="header">Phần header</div>

<!-- Class - Nhóm các phần tử -->
<div class="container main-content">Nội dung chính</div>

<!-- Style - CSS inline -->
<p style="color: red; font-size: 16px;">Văn bản màu đỏ</p>

<!-- Title - Tooltip khi hover -->
<abbr title="HyperText Markup Language">HTML</abbr>

<!-- Data attributes - Lưu trữ dữ liệu tùy chỉnh -->
<div data-user-id="123" data-role="admin">Thông tin người dùng</div>

<!-- Hidden - Ẩn phần tử -->
<div hidden>Nội dung ẩn</div>

<!-- Lang - Ngôn ngữ -->
<p lang="en">This is English text</p>

<!-- Tabindex - Thứ tự tab -->
<button tabindex="1">Nút đầu tiên</button>
<button tabindex="2">Nút thứ hai</button>
```

### Thuộc Tính Accessibility
```html
<!-- ARIA labels -->
<button aria-label="Đóng hộp thoại">×</button>
<input type="text" aria-describedby="help-text">
<div id="help-text">Nhập tên của bạn</div>

<!-- Role -->
<div role="button" tabindex="0">Nút tùy chỉnh</div>
<nav role="navigation">Menu điều hướng</nav>
```

## Thẻ Semantic HTML5

### Cấu Trúc Trang Web Semantic
```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Trang web semantic</title>
</head>
<body>
    <!-- Header của trang -->
    <header>
        <nav>
            <ul>
                <li><a href="#home">Trang chủ</a></li>
                <li><a href="#about">Giới thiệu</a></li>
                <li><a href="#contact">Liên hệ</a></li>
            </ul>
        </nav>
    </header>

    <!-- Nội dung chính -->
    <main>
        <!-- Phần giới thiệu -->
        <section id="about">
            <h1>Giới Thiệu</h1>
            <article>
                <h2>Câu chuyện của chúng tôi</h2>
                <p>Nội dung bài viết...</p>
            </article>
        </section>

        <!-- Thanh bên -->
        <aside>
            <h3>Thông tin thêm</h3>
            <p>Nội dung bổ sung...</p>
        </aside>
    </main>

    <!-- Footer của trang -->
    <footer>
        <p>&copy; 2025 Tên công ty</p>
    </footer>
</body>
</html>
```

### Các Thẻ Semantic Quan Trọng:

#### 1. **`<header>`**
- Chứa phần đầu của trang hoặc section
- Thường chứa logo, menu điều hướng
- Có thể có nhiều header trong một trang

#### 2. **`<nav>`**
- Chứa các liên kết điều hướng chính
- Giúp screen reader nhận biết menu

#### 3. **`<main>`**
- Nội dung chính của trang
- Chỉ có một thẻ main trên mỗi trang
- Không được nằm trong header, footer, aside

#### 4. **`<section>`**
- Nhóm nội dung có liên quan
- Thường có tiêu đề riêng
- Ví dụ: phần giới thiệu, phần dịch vụ

#### 5. **`<article>`**
- Nội dung độc lập, có thể tái sử dụng
- Ví dụ: bài viết blog, tin tức

#### 6. **`<aside>`**
- Nội dung bổ sung, không quan trọng
- Ví dụ: sidebar, quảng cáo

#### 7. **`<footer>`**
- Phần cuối của trang hoặc section
- Thường chứa thông tin liên hệ, bản quyền

## Form và Input

### Cấu Trúc Form Cơ Bản
```html
<form action="/submit" method="POST" enctype="multipart/form-data">
    <!-- Nhóm các field -->
    <fieldset>
        <legend>Thông tin cá nhân</legend>
        
        <!-- Text input -->
        <label for="fullname">Họ và tên:</label>
        <input type="text" id="fullname" name="fullname" required>
        
        <!-- Email input -->
        <label for="email">Email:</label>
        <input type="email" id="email" name="email" required>
        
        <!-- Password input -->
        <label for="password">Mật khẩu:</label>
        <input type="password" id="password" name="password" required>
        
        <!-- Number input -->
        <label for="age">Tuổi:</label>
        <input type="number" id="age" name="age" min="18" max="100">
        
        <!-- Date input -->
        <label for="birthdate">Ngày sinh:</label>
        <input type="date" id="birthdate" name="birthdate">
        
        <!-- File input -->
        <label for="avatar">Ảnh đại diện:</label>
        <input type="file" id="avatar" name="avatar" accept="image/*">
    </fieldset>
    
    <fieldset>
        <legend>Tùy chọn</legend>
        
        <!-- Radio buttons -->
        <p>Giới tính:</p>
        <input type="radio" id="male" name="gender" value="male">
        <label for="male">Nam</label>
        
        <input type="radio" id="female" name="gender" value="female">
        <label for="female">Nữ</label>
        
        <!-- Checkboxes -->
        <p>Sở thích:</p>
        <input type="checkbox" id="music" name="hobbies" value="music">
        <label for="music">Âm nhạc</label>
        
        <input type="checkbox" id="sports" name="hobbies" value="sports">
        <label for="sports">Thể thao</label>
        
        <!-- Select dropdown -->
        <label for="city">Thành phố:</label>
        <select id="city" name="city">
            <option value="">Chọn thành phố</option>
            <option value="hanoi">Hà Nội</option>
            <option value="hcm">TP. Hồ Chí Minh</option>
            <option value="danang">Đà Nẵng</option>
        </select>
        
        <!-- Textarea -->
        <label for="message">Tin nhắn:</label>
        <textarea id="message" name="message" rows="4" cols="50"></textarea>
    </fieldset>
    
    <!-- Submit button -->
    <button type="submit">Gửi thông tin</button>
    <button type="reset">Xóa form</button>
</form>
```

### Các Loại Input Khác
```html
<!-- Search -->
<input type="search" placeholder="Tìm kiếm...">

<!-- URL -->
<input type="url" placeholder="https://example.com">

<!-- Tel -->
<input type="tel" placeholder="+84 123 456 789">

<!-- Color picker -->
<input type="color" value="#ff0000">

<!-- Range slider -->
<input type="range" min="0" max="100" value="50">

<!-- Hidden input -->
<input type="hidden" name="csrf_token" value="abc123">
```

## Metadata và SEO

### Thẻ Meta Quan Trọng
```html
<head>
    <!-- Charset -->
    <meta charset="UTF-8">
    
    <!-- Viewport cho responsive -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- SEO Meta tags -->
    <title>Tiêu đề trang - Từ khóa quan trọng</title>
    <meta name="description" content="Mô tả ngắn gọn về nội dung trang web">
    <meta name="keywords" content="html, css, javascript, web development">
    <meta name="author" content="Tên tác giả">
    
    <!-- Open Graph cho social media -->
    <meta property="og:title" content="Tiêu đề khi chia sẻ">
    <meta property="og:description" content="Mô tả khi chia sẻ">
    <meta property="og:image" content="https://example.com/image.jpg">
    <meta property="og:url" content="https://example.com">
    <meta property="og:type" content="website">
    
    <!-- Twitter Card -->
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Tiêu đề Twitter">
    <meta name="twitter:description" content="Mô tả Twitter">
    <meta name="twitter:image" content="https://example.com/image.jpg">
    
    <!-- Favicon -->
    <link rel="icon" href="./assets/favicon.ico">
    <link rel="apple-touch-icon" href="./assets/apple-touch-icon.png">
    
    <!-- CSS -->
    <link rel="stylesheet" href="./styles/main.css">
    
    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;600;700&display=swap" rel="stylesheet">
</head>
```

## Best Practices

### 1. Cấu Trúc và Tổ Chức
- Sử dụng thụt lề nhất quán (2 hoặc 4 spaces)
- Đặt tên class và id có ý nghĩa
- Sử dụng thẻ semantic đúng mục đích
- Tổ chức code theo từng section rõ ràng

### 2. Accessibility (Khả năng tiếp cận)
```html
<!-- Luôn có alt cho hình ảnh -->
<img src="image.jpg" alt="Mô tả hình ảnh">

<!-- Label cho form inputs -->
<label for="username">Tên đăng nhập:</label>
<input type="text" id="username" name="username">

<!-- Heading hierarchy đúng -->
<h1>Tiêu đề chính</h1>
<h2>Tiêu đề phụ</h2>
<h3>Tiêu đề con</h3>

<!-- Focus indicators -->
<button>Nút có thể focus</button>

<!-- ARIA attributes khi cần -->
<button aria-expanded="false" aria-controls="menu">Menu</button>
```

### 3. Performance
```html
<!-- Lazy loading cho hình ảnh -->
<img src="image.jpg" alt="Mô tả" loading="lazy">

<!-- Preload cho resources quan trọng -->
<link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin>

<!-- Minify HTML trong production -->
<!-- Sử dụng CDN cho libraries -->
```

### 4. SEO
- Sử dụng heading tags đúng thứ tự
- Viết meta description hấp dẫn (150-160 ký tự)
- Sử dụng alt text mô tả cho hình ảnh
- Tạo sitemap.xml
- Sử dụng structured data khi phù hợp

### 5. Validation
- Validate HTML với W3C Validator
- Kiểm tra accessibility với WAVE tool
- Test trên nhiều trình duyệt khác nhau
- Kiểm tra responsive trên nhiều thiết bị

### 6. Comments và Documentation
```html
<!-- ===============================
     HEADER SECTION
=============================== -->
<header>
    <!-- Navigation menu -->
    <nav>
        <!-- Menu items -->
    </nav>
</header>

<!-- ===============================
     MAIN CONTENT
=============================== -->
<main>
    <!-- Content sections -->
</main>
```

## Kết Luận

HTML là nền tảng của web development. Việc hiểu rõ và áp dụng đúng các thẻ HTML, thuộc tính và best practices sẽ giúp bạn tạo ra những trang web có chất lượng cao, dễ tiếp cận và thân thiện với SEO.

Hãy nhớ rằng HTML không chỉ là về cú pháp mà còn về việc tạo ra cấu trúc có ý nghĩa cho nội dung web của bạn.
