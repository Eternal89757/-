<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <title>三色堇 | 个人博客 - 记录思想与生活的斑斓</title>
    <!-- 清新风格，三色堇主题：紫罗兰、淡黄、暖粉 -->
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(145deg, #f9f5ff 0%, #f0e9fa 100%);
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
            color: #2d2a3e;
            line-height: 1.5;
            scroll-behavior: smooth;
        }

        /* 自定义容器 */
        .container {
            max-width: 1280px;
            margin: 0 auto;
            padding: 0 28px;
        }

        /* 头部区域 - 三色堇花语印象 */
        .header {
            padding: 48px 0 32px;
            border-bottom: 1px solid rgba(157, 112, 187, 0.2);
            margin-bottom: 40px;
            position: relative;
        }

        .blog-title {
            display: flex;
            align-items: baseline;
            flex-wrap: wrap;
            justify-content: space-between;
            gap: 20px;
        }

        .title-group h1 {
            font-size: 3.2rem;
            font-weight: 700;
            background: linear-gradient(135deg, #7c3f9b, #d8966e, #f7cd7c);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            letter-spacing: -0.5px;
            margin-bottom: 8px;
        }

        .title-group .tagline {
            font-size: 1rem;
            color: #6b5b7e;
            border-left: 3px solid #e6b17e;
            padding-left: 14px;
            font-weight: 450;
        }

        .nav-links {
            display: flex;
            gap: 28px;
            background: rgba(255, 245, 250, 0.7);
            backdrop-filter: blur(4px);
            padding: 10px 24px;
            border-radius: 60px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.02);
        }

        .nav-links a {
            text-decoration: none;
            font-weight: 550;
            color: #4a3b62;
            transition: 0.2s;
            font-size: 1rem;
        }

        .nav-links a:hover {
            color: #b45f3b;
            transform: translateY(-2px);
        }

        /* 主网格布局：文章 + 侧边栏 */
        .main-grid {
            display: grid;
            grid-template-columns: 1fr 320px;
            gap: 48px;
            margin-bottom: 70px;
        }

        /* 文章卡片样式 */
        .post-card {
            background: #ffffffdd;
            backdrop-filter: blur(2px);
            background: rgba(255, 255, 255, 0.85);
            border-radius: 32px;
            padding: 28px 32px;
            margin-bottom: 32px;
            box-shadow: 0 12px 28px -8px rgba(98, 54, 128, 0.1);
            transition: all 0.25s ease;
            border: 1px solid rgba(216, 176, 232, 0.3);
        }

        .post-card:hover {
            transform: translateY(-4px);
            background: rgba(255, 255, 255, 0.96);
            box-shadow: 0 24px 36px -12px rgba(95, 45, 130, 0.2);
            border-color: #e2c2f0;
        }

        .post-meta {
            display: flex;
            gap: 20px;
            font-size: 0.85rem;
            color: #8a79a2;
            margin-bottom: 16px;
            flex-wrap: wrap;
        }

        .post-meta span {
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }

        .post-title {
            font-size: 1.85rem;
            font-weight: 700;
            margin-bottom: 18px;
            line-height: 1.3;
            color: #2c1e3c;
        }

        .post-title a {
            text-decoration: none;
            color: inherit;
            transition: color 0.2s;
        }

        .post-title a:hover {
            color: #b45f3b;
        }

        .post-excerpt {
            color: #3f3652;
            margin-bottom: 24px;
            font-size: 1rem;
            line-height: 1.6;
        }

        .read-more {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            font-weight: 600;
            color: #9b5fc0;
            text-decoration: none;
            font-size: 0.9rem;
            border-bottom: 2px solid transparent;
            transition: 0.2s;
        }

        .read-more:hover {
            color: #c97e54;
            gap: 12px;
            border-bottom-color: #e6b17e;
        }

        /* 侧边栏样式 (三色堇特色) */
        .sidebar {
            position: sticky;
            top: 30px;
            align-self: start;
        }

        .profile-card {
            background: linear-gradient(125deg, #ffffff 0%, #fef7fc 100%);
            border-radius: 36px;
            padding: 32px 24px;
            text-align: center;
            margin-bottom: 36px;
            box-shadow: 0 12px 28px rgba(101, 57, 128, 0.08);
            border: 1px solid #f3e4ff;
        }

        .avatar {
            width: 110px;
            height: 110px;
            background: linear-gradient(135deg, #d9b48b, #c282b3);
            border-radius: 50%;
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            font-weight: 500;
            color: white;
            box-shadow: 0 12px 18px -6px rgba(128, 70, 100, 0.3);
            transition: transform 0.3s;
        }

        .avatar:hover {
            transform: scale(1.02);
        }

        .profile-card h3 {
            font-size: 1.7rem;
            font-weight: 700;
            color: #482d64;
            margin-bottom: 8px;
        }

        .profile-bio {
            color: #6e5c7e;
            font-size: 0.9rem;
            margin: 16px 0;
            line-height: 1.5;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 20px;
        }

        .social-links a {
            text-decoration: none;
            color: #ab84c4;
            font-weight: 500;
            font-size: 0.85rem;
            background: #f3ebfb;
            padding: 6px 14px;
            border-radius: 40px;
            transition: all 0.2s;
        }

        .social-links a:hover {
            background: #e4d2f5;
            color: #8b4e6e;
        }

        /* 近期文章 / 分类 */
        .widget {
            background: rgba(255, 252, 245, 0.8);
            backdrop-filter: blur(2px);
            border-radius: 28px;
            padding: 24px;
            margin-bottom: 30px;
            border: 1px solid #ecddfa;
        }

        .widget h4 {
            font-size: 1.3rem;
            font-weight: 600;
            margin-bottom: 18px;
            color: #4c2c6e;
            border-left: 5px solid #e6b17e;
            padding-left: 14px;
        }

        .recent-list {
            list-style: none;
        }

        .recent-list li {
            margin-bottom: 16px;
            border-bottom: 1px dashed #e7d6f0;
            padding-bottom: 12px;
        }

        .recent-list li:last-child {
            border-bottom: none;
        }

        .recent-list a {
            text-decoration: none;
            font-weight: 500;
            color: #4a3a60;
            display: block;
            transition: 0.2s;
        }

        .recent-list a:hover {
            color: #c5794b;
            transform: translateX(4px);
        }

        .recent-date {
            font-size: 0.7rem;
            color: #a58eb9;
            display: block;
            margin-top: 4px;
        }

        .tag-cloud {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            margin-top: 12px;
        }

        .tag {
            background: #efe3fc;
            padding: 6px 16px;
            border-radius: 50px;
            font-size: 0.8rem;
            font-weight: 500;
            color: #6b448b;
            transition: all 0.1s;
        }

        .tag:hover {
            background: #e2caf5;
            color: #b44e2c;
            cursor: default;
        }

        /* 页脚 */
        .footer {
            text-align: center;
            padding: 40px 0 32px;
            border-top: 1px solid rgba(151, 111, 188, 0.2);
            margin-top: 20px;
            color: #7a6890;
            font-size: 0.85rem;
        }

        .footer a {
            color: #9b6bb3;
            text-decoration: none;
        }

        /* 响应式布局 */
        @media (max-width: 880px) {
            .main-grid {
                grid-template-columns: 1fr;
                gap: 32px;
            }
            .sidebar {
                position: static;
            }
            .blog-title {
                flex-direction: column;
                align-items: flex-start;
            }
            .nav-links {
                align-self: flex-start;
            }
            .post-title {
                font-size: 1.55rem;
            }
            .container {
                padding: 0 20px;
            }
        }

        @media (max-width: 550px) {
            .header {
                padding: 32px 0 24px;
            }
            .title-group h1 {
                font-size: 2.4rem;
            }
            .post-card {
                padding: 20px;
            }
        }

        /* 手绘风格装饰 三色堇元素点缀 */
        .pansy-bg {
            position: fixed;
            bottom: 20px;
            right: 20px;
            opacity: 0.2;
            pointer-events: none;
            font-size: 70px;
            z-index: 0;
        }
        @media (max-width: 600px) {
            .pansy-bg {
                display: none;
            }
        }
        /* 文章内容模拟高亮 */
        blockquote {
            border-left: 4px solid #e6b17e;
            padding-left: 18px;
            color: #5b4b70;
            margin: 18px 0;
            font-style: italic;
        }
    </style>
</head>
<body>
<div class="pansy-bg"></div>
<div class="container">
    <!-- 头部区域 -->
    <header class="header">
        <div class="blog-title">
            <div class="title-group">
                <h1>三色堇·博客</h1>
                <div class="tagline">「思想如花瓣，三色皆斑斓」— 记录生活、艺术与哲思</div>
            </div>
            <div class="nav-links">
                <a href="#">首页</a>
                <a href="#">文章</a>
                <a href="#">关于</a>
                <a href="#">光影集</a>
            </div>
        </div>
    </header>

    <!-- 主要内容区 网格布局 -->
    <div class="main-grid">
        <!-- 左侧：博客文章列表 -->
        <main class="posts-area">
            <!-- 文章 1 -->
            <article class="post-card">
                <div class="post-meta">
                    <span> 2025年4月12日</span>
                    <span> 生活随想 · 植物笔记</span>
                    <span> 6分钟阅读</span>
                </div>
                <h2 class="post-title"><a href="#">三色堇的花语：沉思、请想念我，与阳光的约定</a></h2>
                <div class="post-excerpt">
                    三色堇，每一片花瓣都承载着不同的情绪。紫色代表深沉的思念，黄色象征跃动的阳光，白色则是初心的纯净。在伦敦的午后，我漫步于邱园，忽然被一片三色堇花海吸引，它们像是一幅印象派的画作，轻声低语着温柔的秘密...
                </div>
                <a href="#" class="read-more">阅读全文 →</a>
            </article>

            <!-- 文章 2 更有个人博客深度 -->
            <article class="post-card">
                <div class="post-meta">
                    <span> 2025年3月28日</span>
                    <span> 摄影手记 · 城市光影</span>
                    <span> 4分钟阅读</span>
                </div>
                <h2 class="post-title"><a href="#">春日漫步：镜头下的旧书店与猫</a></h2>
                <div class="post-excerpt">
                    街角的梧桐刚刚抽芽，阳光像碎金洒在泛黄的书脊上。偶遇一只慵懒的橘猫，它蜷在《追忆似水年华》的书堆旁，仿佛书中的主角。用富士相机记录下这一刻，色彩让我想起三色堇的温暖对比——生活需要偶尔的慢快门...
                </div>
                <a href="#" class="read-more">阅读全文 →</a>
            </article>

            <!-- 文章 3 -->
            <article class="post-card">
                <div class="post-meta">
                    <span> 2025年3月15日</span>
                    <span> 哲思 · 美学</span>
                    <span> 8分钟阅读</span>
                </div>
                <h2 class="post-title"><a href="#">“三色”的隐喻：创造与平衡的艺术</a></h2>
                <div class="post-excerpt">
                    无论是音乐中的三和弦，还是绘画中的三原色，亦或是我们博客名字里的三色堇，数字三始终象征着稳定与变化。在纷繁的日常中，如何保持内心三种力量的和谐？理性、情感与直觉，像花瓣一样各自绽放又彼此依偎...
                </div>
                <a href="#" class="read-more">阅读全文 →</a>
            </article>

            <!-- 文章4 增添一点诗歌气息 -->
            <article class="post-card">
                <div class="post-meta">
                    <span> 2025年2月20日</span>
                    <span> 诗歌 · 深夜电台</span>
                    <span> 3分钟阅读</span>
                </div>
                <h2 class="post-title"><a href="#">《堇色短诗》—— 给你三行，关于春天</a></h2>
                <div class="post-excerpt">
                    “第一行紫色，是未说出口的秘密 / 第二行暖黄，是你递来的蜂蜜水 / 第三行粉白，是我们的影子重叠在木椅。” 春天适合写一些轻盈的诗，就像三色堇在风里轻颤。这篇分享最近私藏的短句和灵感来源...
                </div>
                <a href="#" class="read-more">阅读全文 →</a>
            </article>

            <!-- 分页占位示意 静态博客风格 -->
            <div style="display: flex; justify-content: center; gap: 12px; margin-top: 20px;">
                <span style="background: #efe3fc; padding: 8px 16px; border-radius: 30px;">« 上一页</span>
                <span style="background: #dcc2f0; padding: 8px 16px; border-radius: 30px; color:#2d1b42;">1</span>
                <span style="background: #f3eafb; padding: 8px 16px; border-radius: 30px;">2</span>
                <span style="background: #f3eafb; padding: 8px 16px; border-radius: 30px;">3</span>
                <span style="background: #efe3fc; padding: 8px 16px; border-radius: 30px;">下一页 »</span>
            </div>
        </main>

        <!-- 右侧边栏：博主信息 + 近期文章 + 标签云 (三色堇特色) -->
        <aside class="sidebar">
            <!-- 个人信息卡 -->
            <div class="profile-card">
                <div class="avatar">
                    
                </div>
                <h3>林堇 / Viora</h3>
                <div class="profile-bio">
                    自由撰稿人 & 野生摄影师。<br>
                    热爱植物、文字与光影。<br>
                    相信每一种人生都拥有三色堇般的多面之美。<br>
                    现居杭州，用博客收集世界的温柔。
                </div>
                <div class="social-links">
                    <a href="#"> INS</a>
                    <a href="#"> 小红书</a>
                    <a href="#"> 豆瓣</a>
                </div>
            </div>

            <!-- 近期文章 widget -->
            <div class="widget">
                <h4> 近期精选</h4>
                <ul class="recent-list">
                    <li><a href="#">三色堇的花语：沉思、请想念我，与阳光的约定</a><span class="recent-date">2025-04-12</span></li>
                    <li><a href="#">春日漫步：镜头下的旧书店与猫</a><span class="recent-date">2025-03-28</span></li>
                    <li><a href="#">“三色”的隐喻：创造与平衡的艺术</a><span class="recent-date">2025-03-15</span></li>
                    <li><a href="#">堇色短诗三首：献给傍晚的风</a><span class="recent-date">2025-02-20</span></li>
                    <li><a href="#">冬日阳台植物手记 | 三色堇养护指南</a><span class="recent-date">2025-01-08</span></li>
                </ul>
            </div>

            <!-- 文章分类 / 标签云 呼应三色堇的三种颜色 -->
            <div class="widget">
                <h4> 花语标签</h4>
                <div class="tag-cloud">
                    <span class="tag">#三色堇</span>
                    <span class="tag">#生活灵感</span>
                    <span class="tag">#摄影美学</span>
                    <span class="tag">#植物笔记</span>
                    <span class="tag">#城市漫游</span>
                    <span class="tag">#诗歌与哲学</span>
                    <span class="tag">#慢生活</span>
                    <span class="tag">#手作时光</span>
                    <span class="tag">#阅读清单</span>
                </div>
            </div>

            <!-- 一个三色堇小诗摘录 -->
            <div class="widget" style="background: #faf2e8;">
                <h4> 今日花笺</h4>
                <p style="font-style: italic; color:#57496e; font-size:0.9rem; line-height:1.5">
                    “你从三月的山坡走来，<br>
                    披着紫色的薄暮与金的晨光，<br>
                    每一片花瓣都是大地的情书。”<br>
                    —— 《致三色堇》
                </p>
            </div>
        </aside>
    </div>

    <!-- 页脚部分，简单友好 -->
    <footer class="footer">
        <p>© 2025 三色堇个人博客 | 由心而作 · 感谢每一次阅读 | 主题灵感源自 Viola tricolor</p>
        <p style="margin-top: 12px;"> 联络: pansy.blog@flower.com | 本站所有图文均为原创，转载请标明出处</p>
        <p style="margin-top: 10px; font-size:0.75rem;"> 以三色堇之名，珍藏生活的每一种颜色 </p>
    </footer>
</div>
<!-- 极简浮窗点缀, 鼠标移动特效无需复杂，保持干净 -->
</body>
</html>
