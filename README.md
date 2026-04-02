[index.html.html](https://github.com/user-attachments/files/26448190/index.html.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="木头三角洲电竞 - 专业纯绿护航服务">
    <title>木头三角洲电竞 | 专业安全护航</title>
    
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=SF+Pro+Display:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --apple-blue: #0071e3;
        }
        
        body {
            font-family: 'SF Pro Display', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: #ffffff;
            color: #111111;
            line-height: 1.8;
        }
        
        .navbar {
            background-color: rgba(255,255,255,0.95);
            backdrop-filter: blur(30px);
            box-shadow: 0 1px 0 rgba(0,0,0,0.1);
        }
        
        .hero {
            height: 100vh;
            min-height: 680px;
            background: linear-gradient(rgba(0,0,0,0.65), rgba(0,0,0,0.65)), 
                        url('https://picsum.photos/id/870/1920/1080') center/cover no-repeat;
            display: flex;
            align-items: center;
            color: white;
            text-align: center;
        }
        
        .hero h1 {
            font-size: clamp(2.8rem, 5.8vw, 4.1rem);
            font-weight: 700;
            letter-spacing: -0.03em;
        }
        
        .section {
            padding: 120px 0;
        }
        
        .section-title {
            font-size: clamp(2.4rem, 4.8vw, 3.2rem);
            font-weight: 700;
            letter-spacing: -0.04em;
        }
        
        .price-card {
            transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.4s ease;
            border: none;
            border-radius: 18px;
        }
        
        .price-card:hover {
            transform: translateY(-12px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }
        
        .btn-apple {
            background-color: var(--apple-blue);
            color: white;
            border-radius: 9999px;
            padding: 14px 40px;
            font-weight: 600;
            font-size: 1.15rem;
            transition: all 0.3s ease;
        }
        
        .btn-apple:hover {
            background-color: #0061c2;
            transform: scale(1.05);
        }
        
        .game-img {
            width: 100%;
            height: 220px;
            object-fit: cover;
            border-radius: 16px;
        }
        
        .qr-code {
            width: 280px;
            height: 280px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
        }
        
        html { scroll-behavior: smooth; }
    </style>
</head>
<body>

    <!-- 苹果式导航栏 -->
    <nav class="navbar navbar-expand-lg fixed-top">
        <div class="container">
            <a class="navbar-brand fw-semibold fs-4" href="#">木头三角洲电竞</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navMenu">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navMenu">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item"><a class="nav-link px-4" href="#hero">首页</a></li>
                    <li class="nav-item"><a class="nav-link px-4" href="#pricing">价格</a></li>
                    <li class="nav-item"><a class="nav-link px-4" href="#advantages">优势</a></li>
                    <li class="nav-item"><a class="nav-link px-4" href="#qrcode">客服QQ</a></li>
                    <li class="nav-item"><a class="nav-link px-4" href="#contact">联系我们</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- 英雄区 -->
    <section id="hero" class="hero">
        <div class="container">
            <div class="row justify-content-center">
                <div class="col-lg-9">
                    <h1>木头三角洲电竞<br>专业护航服务</h1>
                    <p class="lead fs-3 mt-4 mb-5 opacity-90">
                        纯绿手动操作 · 快速匹配<br>
                        让每一次三角洲行动都充满乐趣与收益
                    </p>
                    <a href="#pricing" class="btn btn-apple btn-lg px-5 py-3">查看价格</a>
                </div>
            </div>
        </div>
    </section>

    <!-- 价格区 -->
    <section id="pricing" class="section bg-light">
        <div class="container">
            <div class="text-center mb-5">
                <h2 class="section-title">选择适合你的套餐</h2>
            </div>
            <div class="row g-5 justify-content-center">
                <div class="col-lg-4 col-md-6">
                    <div class="card price-card h-100 text-center p-5 bg-white">
                        <img src="https://picsum.photos/id/870/800/600" alt="基础护航" class="game-img mb-4">
                        <h5 class="mb-3">基础护航</h5>
                        <h2 class="display-5 fw-bold">¥68</h2>
                        <p class="text-muted mb-4">/局（机密地图）</p>
                        <ul class="list-unstyled mb-5">
                            <li class="mb-3">✓ 保底400万+收益</li>
                            <li class="mb-3">✓ 新手友好</li>
                            <li class="mb-3">✓ 快乐撤离</li>
                        </ul>
                        <a href="#contact" class="btn btn-apple w-100">选择此套餐</a>
                    </div>
                </div>
                <div class="col-lg-4 col-md-6">
                    <div class="card price-card h-100 text-center p-5 bg-white position-relative">
                        <span class="badge bg-primary position-absolute top-0 start-50 translate-middle px-4 py-2">推荐</span>
                        <img src="https://picsum.photos/id/1015/800/600" alt="高级护航" class="game-img mb-4">
                        <h5 class="mb-3">高级护航</h5>
                        <h2 class="display-5 fw-bold">¥128</h2>
                        <p class="text-muted mb-4">/局（绝密地图）</p>
                        <ul class="list-unstyled mb-5">
                            <li class="mb-3">✓ 保底800万+收益</li>
                            <li class="mb-3">✓ 高手配置</li>
                            <li class="mb-3">✓ 失败重来</li>
                        </ul>
                        <a href="#contact" class="btn btn-apple w-100">选择此套餐</a>
                    </div>
                </div>
                <div class="col-lg-4 col-md-6">
                    <div class="card price-card h-100 text-center p-5 bg-white">
                        <img src="https://picsum.photos/id/133/800/600" alt="小时双护" class="game-img mb-4">
                        <h5 class="mb-3">小时双护</h5>
                        <h2 class="display-5 fw-bold">¥180</h2>
                        <p class="text-muted mb-4">/小时</p>
                        <ul class="list-unstyled mb-5">
                            <li class="mb-3">✓ 自定义地图</li>
                            <li class="mb-3">✓ 语音陪伴</li>
                            <li class="mb-3">✓ 长期优惠</li>
                        </ul>
                        <a href="#contact" class="btn btn-apple w-100">选择此套餐</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 优势区 -->
    <section id="advantages" class="section">
        <div class="container">
            <div class="text-center mb-5">
                <h2 class="section-title">为什么选择木头三角洲电竞</h2>
            </div>
            <div class="row g-5">
                <div class="col-md-4 text-center">
                    <img src="https://picsum.photos/id/870/800/600" alt="纯绿" class="game-img mb-4">
                    <h5>纯绿手动操作</h5>
                    <p class="text-muted">真实玩家手动护航，账号安全有保障。</p>
                </div>
                <div class="col-md-4 text-center">
                    <img src="https://picsum.photos/id/1015/800/600" alt="快速" class="game-img mb-4">
                    <h5>5分钟快速匹配</h5>
                    <p class="text-muted">提交需求后快速为您匹配护航员。</p>
                </div>
                <div class="col-md-4 text-center">
                    <img src="https://picsum.photos/id/133/800/600" alt="保障" class="game-img mb-4">
                    <h5>玩得开心最重要</h5>
                    <p class="text-muted">未达到预期可反馈调整。</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 客服QQ区块 -->
    <section id="qrcode" class="section bg-light">
        <div class="container">
            <div class="text-center">
                <h2 class="section-title mb-4">客服QQ</h2>
                <p class="fs-4 mb-4">1821920064</p>
                <img src="https://i.postimg.cc/brHbF85W/1aafb9ca74cf6c06bceb5ce7a89db37a.png" 
                     alt="客服QQ二维码" 
                     class="qr-code mx-auto mb-4">
                <p class="text-muted">扫码添加好友，备注“木头三角洲电竞”即可快速开黑</p>
            </div>
        </div>
    </section>

    <!-- 联系下单区 -->
    <section id="contact" class="section">
        <div class="container">
            <div class="row justify-content-center">
                <div class="col-lg-7">
                    <div class="text-center mb-5">
                        <h2 class="section-title">准备好开始了吗？</h2>
                        <p class="fs-5 text-muted">填写信息，我们会尽快联系您</p>
                    </div>
                    <div class="card border-0 shadow-sm p-5">
                        <form id="orderForm">
                            <div class="mb-4">
                                <input type="text" class="form-control form-control-lg" placeholder="您的游戏ID" required>
                            </div>
                            <div class="mb-4">
                                <input type="text" class="form-control form-control-lg" placeholder="您的联系方式（微信或QQ）" required>
                            </div>
                            <div class="mb-4">
                                <select class="form-select form-select-lg">
                                    <option>基础护航 ¥68/局</option>
                                    <option>高级护航 ¥128/局</option>
                                    <option>小时双护 ¥180/小时</option>
                                </select>
                            </div>
                            <button type="submit" class="btn btn-apple btn-lg w-100">提交需求</button>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 页脚 -->
    <footer class="py-5 bg-white border-top text-center text-muted small">
        <p>© 2026 木头三角洲电竞 | 所有权利保留</p>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
    <script>
        document.getElementById('orderForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('需求已提交！我们会尽快通过您提供的联系方式联系您。');
        });
    </script>
</body>
</html>
