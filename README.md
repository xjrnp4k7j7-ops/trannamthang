<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mr. Trần Nam Thắng - Celadon</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #e8f4f8 0%, #d0e8f2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            background: white;
            border-radius: 20px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
            max-width: 500px;
            width: 100%;
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #1a7a8e 0%, #2a9db0 100%);
            padding: 40px 30px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .header::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 200px;
            height: 200px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
        }

        .logo-container {
            position: relative;
            z-index: 1;
            margin-bottom: 20px;
        }

        .logo {
            width: 100px;
            height: 100px;
            background: rgba(255, 255, 255, 0.95);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            font-size: 48px;
            font-weight: bold;
            color: #1a7a8e;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
            padding: 10px;
        }

        .logo img {
            width: 100%;
            height: 100%;
            object-fit: contain;
        }

        .upload-section {
            padding: 20px 30px;
            background: #f0f8fa;
            border-bottom: 1px solid #e0e0e0;
            text-align: center;
        }

        .upload-label {
            display: block;
            font-size: 13px;
            color: #666;
            margin-bottom: 10px;
            font-weight: 600;
        }

        #logoUpload {
            padding: 8px 15px;
            background: white;
            border: 2px solid #1a7a8e;
            border-radius: 6px;
            cursor: pointer;
            font-size: 13px;
            color: #1a7a8e;
            font-weight: 600;
            transition: all 0.3s ease;
        }

        #logoUpload:hover {
            background: #1a7a8e;
            color: white;
        }

        .celadon-text {
            color: white;
            font-size: 24px;
            font-weight: 700;
            letter-spacing: 2px;
            margin-bottom: 5px;
        }

        .name {
            color: rgba(255, 255, 255, 0.95);
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 5px;
        }

        .title {
            color: rgba(255, 255, 255, 0.8);
            font-size: 14px;
            letter-spacing: 0.5px;
        }

        .content {
            padding: 30px;
        }

        .contact-section {
            margin-bottom: 30px;
        }

        .contact-item {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
            padding: 12px 15px;
            background: #f0f8fa;
            border-radius: 10px;
            transition: all 0.3s ease;
            text-decoration: none;
            color: #1a7a8e;
        }

        .contact-item:hover {
            background: #e0f0f7;
            transform: translateX(5px);
            box-shadow: 0 3px 10px rgba(26, 122, 142, 0.1);
        }

        .contact-icon {
            width: 40px;
            height: 40px;
            background: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 15px;
            color: #1a7a8e;
            font-size: 20px;
            flex-shrink: 0;
        }

        .contact-info {
            flex: 1;
        }

        .contact-label {
            font-size: 12px;
            color: #999;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .contact-value {
            font-size: 15px;
            font-weight: 600;
            color: #1a7a8e;
            margin-top: 2px;
        }

        .divider {
            height: 1px;
            background: #e0e0e0;
            margin: 20px 0;
        }

        .company-info {
            background: #f9fafb;
            padding: 15px;
            border-radius: 10px;
            font-size: 13px;
            line-height: 1.8;
            color: #666;
        }

        .company-info strong {
            color: #1a7a8e;
            display: block;
            margin-bottom: 10px;
            font-size: 14px;
        }

        .info-row {
            display: flex;
            margin-bottom: 8px;
        }

        .info-label {
            width: 40px;
            color: #1a7a8e;
            font-weight: 600;
        }

        .info-value {
            flex: 1;
            color: #666;
        }

        .footer {
            padding: 15px 30px;
            background: #f9fafb;
            text-align: center;
            font-size: 12px;
            color: #999;
            border-top: 1px solid #e0e0e0;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-top: 10px;
        }

        .social-btn {
            width: 35px;
            height: 35px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            background: #e0e0e0;
            color: #1a7a8e;
            text-decoration: none;
            font-size: 16px;
            transition: all 0.3s ease;
        }

        .social-btn:hover {
            background: #1a7a8e;
            color: white;
        }

        @media (max-width: 480px) {
            .content {
                padding: 20px;
            }

            .contact-item {
                padding: 10px 12px;
            }

            .contact-icon {
                width: 36px;
                height: 36px;
                font-size: 18px;
            }

            .contact-value {
                font-size: 14px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Upload Section -->
        <div class="upload-section">
            <label class="upload-label">📤 Tải lên logo của bạn:</label>
            <input type="file" id="logoUpload" accept="image/*" />
        </div>

        <!-- Header -->
        <div class="header">
            <div class="logo-container">
                <div class="logo" id="logoContainer">
                    <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
                        <!-- Outer arc top-right -->
                        <path d="M 100 20 A 80 80 0 0 1 140 30" stroke="#1a7a8e" stroke-width="25" fill="none" stroke-linecap="round"/>
                        
                        <!-- Outer arc bottom-right -->
                        <path d="M 150 80 A 80 80 0 0 1 140 170" stroke="#1a7a8e" stroke-width="25" fill="none" stroke-linecap="round"/>
                        
                        <!-- Outer arc bottom-left -->
                        <path d="M 60 170 A 80 80 0 0 1 50 80" stroke="#1a7a8e" stroke-width="25" fill="none" stroke-linecap="round"/>
                        
                        <!-- Inner arc top-left -->
                        <path d="M 60 80 A 40 40 0 0 1 100 50" stroke="#1a7a8e" stroke-width="25" fill="none" stroke-linecap="round"/>
                        
                        <!-- Inner arc bottom -->
                        <path d="M 100 150 A 40 40 0 0 1 60 120" stroke="#1a7a8e" stroke-width="25" fill="none" stroke-linecap="round"/>
                    </svg>
                </div>
                <div class="celadon-text">CELADON</div>
            </div>
            <div class="name">Mr. Trần Nam Thắng</div>
            <div class="title">CHỦ TÍCH HĐQT</div>
        </div>

        <!-- Content -->
        <div class="content">
            <!-- Phone Contact -->
            <a href="tel:0967573573" class="contact-item">
                <div class="contact-icon">📞</div>
                <div class="contact-info">
                    <div class="contact-label">Điện thoại</div>
                    <div class="contact-value">0967 573 573</div>
                </div>
            </a>

            <!-- Email Contact -->
            <a href="mailto:thang.tran@celadon.vn" class="contact-item">
                <div class="contact-icon">✉️</div>
                <div class="contact-info">
                    <div class="contact-label">Email</div>
                    <div class="contact-value">thang.tran@celadon.vn</div>
                </div>
            </a>

            <!-- Company Info -->
            <div class="divider"></div>
            <div class="company-info">
                <strong>CÔNG TY CỔ PHẦN TIẾP THỊ & TRUYỀN THÔNG CELADON</strong>
                
                <div class="info-row">
                    <div class="info-label">HQ:</div>
                    <div class="info-value">Số 22 Hộ Giám, Phường Văn Miếu - Quốc Tử Giám, Thành phố Hà Nội</div>
                </div>

                <div class="info-row">
                    <div class="info-label">RO:</div>
                    <div class="info-value">Số 2a Đỗ Quang, Phường Thạnh Xuân, Thành phố Hà Nội</div>
                </div>

                <div class="info-row">
                    <div class="info-label">P:</div>
                    <div class="info-value">04 3541 2585</div>
                </div>

                <div class="info-row">
                    <div class="info-label">E:</div>
                    <div class="info-value">info@celadon.vn</div>
                </div>

                <div class="info-row">
                    <div class="info-label">W:</div>
                    <div class="info-value"><a href="https://www.celadon.vn" style="color: #1a7a8e; text-decoration: none;">www.celadon.vn</a></div>
                </div>
            </div>
        </div>

        <!-- Footer -->
        <div class="footer">
            <p>Scan để lưu thông tin liên hệ</p>
            <div class="social-links">
                <a href="https://www.celadon.vn" class="social-btn" title="Website">🌐</a>
                <a href="mailto:info@celadon.vn" class="social-btn" title="Email">✉️</a>
            </div>
        </div>
    </div>

    <script>
        // Handle logo upload
        document.getElementById('logoUpload').addEventListener('change', function(event) {
            const file = event.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    const logoContainer = document.getElementById('logoContainer');
                    logoContainer.innerHTML = '<img src="' + e.target.result + '" alt="Logo" />';
                    
                    // Lưu logo vào localStorage để giữ lại khi reload trang
                    localStorage.setItem('celadonLogo', e.target.result);
                };
                reader.readAsDataURL(file);
            }
        });

        // Load logo từ localStorage khi trang load
        window.addEventListener('load', function() {
            const savedLogo = localStorage.getItem('celadonLogo');
            if (savedLogo) {
                const logoContainer = document.getElementById('logoContainer');
                logoContainer.innerHTML = '<img src="' + savedLogo + '" alt="Logo" />';
            }
        });
    </script>
</body>
</html>
