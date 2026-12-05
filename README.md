<!DOCTYPE html>
<html lang="am" dir="ltr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rimna Juice and Cafe - Menu</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@500;700&family=Noto+Sans+Ethiopic:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #0d0d0d;
            --card-dark: #161616;
            --surface-dark: #1f1f1f;
            --gold: #d4af37;
            --gold-light: #f0d378;
            --text-main: #f5f5f5;
            --text-muted: #b8b2a6;
            --border-gold: rgba(212, 175, 55, 0.32);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-main);
            padding: 24px 16px;
            font-family: 'Noto Sans Ethiopic', 'Cairo', sans-serif;
            line-height: 1.5;
        }

        body.ar {
            font-family: 'Cairo', 'Noto Sans Ethiopic', sans-serif;
        }

        .menu-container {
            max-width: 580px;
            margin: 0 auto;
            background: var(--card-dark);
            border: 1px solid var(--border-gold);
            border-radius: 22px;
            box-shadow: 0 14px 40px rgba(0, 0, 0, 0.65);
            overflow: hidden;
        }

        header {
            background: linear-gradient(160deg, #1b1710 0%, #0b0b0b 100%);
            border-bottom: 1px solid var(--border-gold);
            text-align: center;
            padding: 0;
        }

        .header-banner {
            width: 100%;
            height: 240px;
            object-fit: cover;
            object-position: center 15%;
            display: block;
            border-bottom: 1px solid var(--border-gold);
        }

        .header-content {
            padding: 22px 18px 24px;
        }

        header h1 {
            font-size: 26px;
            color: var(--gold-light);
            margin-bottom: 16px;
            font-weight: 700;
            letter-spacing: 0.4px;
            line-height: 1.3;
        }

        .lang-switch {
            display: inline-flex;
            background: #121212;
            border: 1px solid var(--border-gold);
            border-radius: 30px;
            padding: 4px;
            gap: 4px;
        }

        .lang-btn {
            border: none;
            background: transparent;
            color: var(--text-muted);
            padding: 8px 22px;
            border-radius: 24px;
            font-size: 15px;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.25s ease;
            font-family: inherit;
        }

        .lang-btn.active {
            background: linear-gradient(135deg, #e5c158, #b88e1d);
            color: #111111;
            box-shadow: 0 2px 10px rgba(212, 175, 55, 0.35);
        }

        .section {
            padding: 24px 22px;
            border-bottom: 1px solid rgba(212, 175, 55, 0.16);
        }

        .section:last-of-type {
            border-bottom: none;
        }

        .section-title {
            font-size: 20px;
            color: var(--gold);
            margin-bottom: 18px;
            font-weight: 700;
            border-left: 4px solid var(--gold);
            padding-left: 12px;
        }

        body.ar .section-title {
            border-left: none;
            border-right: 4px solid var(--gold);
            padding-left: 0;
            padding-right: 12px;
        }

        .menu-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 14px 12px;
            margin-bottom: 10px;
            background: var(--surface-dark);
            border: 1px solid rgba(255, 255, 255, 0.05);
            border-radius: 16px;
            gap: 14px;
        }

        .menu-item:last-child {
            margin-bottom: 0;
        }

        .item-info {
            display: flex;
            align-items: center;
            gap: 15px;
            min-width: 0;
        }

        .item-img {
            width: 78px;
            height: 78px;
            border-radius: 14px;
            object-fit: cover;
            border: 1px solid var(--border-gold);
            background-color: #262626;
            flex-shrink: 0;
            color: var(--gold-light);
            font-size: 11px;
        }

        .item-name {
            font-size: 17.5px;
            font-weight: 600;
            color: var(--text-main);
        }

        .item-price {
            font-size: 16px;
            font-weight: 700;
            color: var(--gold-light);
            background: rgba(212, 175, 55, 0.12);
            border: 1px solid var(--border-gold);
            padding: 8px 14px;
            border-radius: 22px;
            white-space: nowrap;
            flex-shrink: 0;
        }

        footer {
            text-align: center;
            padding: 20px 18px;
            background: #101010;
            border-top: 1px solid var(--border-gold);
            font-size: 14px;
            color: var(--gold);
        }

        @media (max-width: 460px) {
            .header-banner {
                height: 200px;
            }
            header h1 {
                font-size: 22px;
            }
            .item-img {
                width: 68px;
                height: 68px;
            }
            .item-name {
                font-size: 16px;
            }
            .item-price {
                font-size: 15px;
                padding: 7px 12px;
            }
        }
    </style>
</head>
<body>

<div class="menu-container">
    <header>
        <img src="banner.jpg" onerror="this.onerror=null; this.src='https://i.pinimg.com/474x/92/31/7c/92317cbd8d89ea03ddf7e2e7773b10fd.jpg';" alt="Rimna Juice and Cafe Banner" class="header-banner">
        <div class="header-content">
            <h1 data-am="ሪምና ጁስ እና ካፌ" data-ar="مقهى وعصائر ريمنا">ሪምና ጁስ እና ካፌ</h1>
            <div class="lang-switch">
                <button class="lang-btn active" id="btn-am" onclick="setLang('am')">አማርኛ</button>
                <button class="lang-btn" id="btn-ar" onclick="setLang('ar')">العربية</button>
            </div>
        </div>
    </header>

    <!-- Fresh Fruit Juices -->
    <div class="section">
        <div class="section-title" data-am="ትኩስ የፍራፍሬ ጁሶች" data-ar="عصائر فواكه طازجة">ትኩስ የፍራፍሬ ጁሶች</div>

        <div class="menu-item">
            <div class="item-info">
                <img src="https://images.unsplash.com/photo-1546173159-315724a31696?auto=format&fit=crop&w=240&q=80" alt="Mango" class="item-img">
                <span class="item-name" data-am="የማንጎ ጁስ" data-ar="عصير مانجو">የማንጎ ጁስ</span>
            </div>
            <span class="item-price" data-am="10 ሪያል" data-ar="10 ريال">10 ሪያል</span>
        </div>

        <div class="menu-item">
            <div class="item-info">
                <img src="https://thumbs.dreamstime.com/b/bright-green-avocado-smoothie-plastic-cup-whipped-cream-topping-straw-fresh-avocados-float-around-drink-against-vibrant-402885905.jpg" alt="Avocado" class="item-img">
                <span class="item-name" data-am="የአቮካዶ ጁስ" data-ar="عصير أفوكادو">የአቮካዶ ጁስ</span>
            </div>
            <span class="item-price" data-am="10 ሪያል" data-ar="10 ريال">10 ሪያል</span>
        </div>

        <div class="menu-item">
            <div class="item-info">
                <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRclzqRlUUs-cRKDQ61d0KtOFPXHzfByy8a14VeqrWr-3Ns6ZUxh6Szqb76&s=10" alt="Watermelon" class="item-img">
                <span class="item-name" data-am="የሀብሀብ ጁስ" data-ar="عصير بطيخ">የሀብሀብ ጁስ</span>
            </div>
            <span class="item-price" data-am="10 ሪያል" data-ar="10 ريال">10 ሪያል</span>
        </div>

        <div class="menu-item">
            <div class="item-info">
                <img src="https://images.unsplash.com/photo-1613478223719-2ab802602423?auto=format&fit=crop&w=240&q=80" alt="Orange" class="item-img">
                <span class="item-name" data-am="የብርቱካን ጁስ" data-ar="عصير برتقال">የብርቱካን ጁስ</span>
            </div>
            <span class="item-price" data-am="10 ሪያል" data-ar="10 ريال">10 ሪያል</span>
        </div>

        <div class="menu-item">
            <div class="item-info">
                <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRnA1tKSjL8ODDkA7Ej6x7YFDJf5HcYwi6hRIFVlj_jLBdM9r0VXF4hyf0&s=10" alt="Apple" class="item-img">
                <span class="item-name" data-am="የአፕል ጁስ" data-ar="عصير تفاح">የአፕል ጁስ</span>
            </div>
            <span class="item-price" data-am="10 ሪያል" data-ar="10 ريال">10 ሪያል</span>
        </div>
    </div>

    <!-- Coffee -->
    <div class="section">
        <div class="section-title" data-am="ቡና" data-ar="القهوة">ቡና</div>

        <div class="menu-item">
            <div class="item-info">
                <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQAjJ0wTiyQZNqz0rxNAI-GLsssmVBnnqxGTMxpOLgwlA&s=10" alt="Sini Coffee" class="item-img">
                <span class="item-name" data-am="የኢትዮጵያ ቡና (በሲኒ)" data-ar="قهوة إثيوبية (فنجان)">የኢትዮጵያ ቡና (በሲኒ)</span>
            </div>
            <span class="item-price" data-am="5 ሪያል" data-ar="5 ريال">5 ሪያል</span>
        </div>

        <div class="menu-item">
            <div class="item-info">
                <img src="https://cdn.getyourguide.com/image/format=auto%2Cfit=crop%2Cgravity=auto%2Cquality=60%2Cwidth=375%2Cheight=375%2Cdpr=2/tour_img/ef764be4bb01acd7264abd0d1a2f41e6679e41f48bc96b0258ac7a2196fa4567.jpg" alt="Jebena" class="item-img">
                <span class="item-name" data-am="ሙሉ የጀበና ቡና" data-ar="جبنة قهوة كاملة">ሙሉ የጀበና ቡና</span>
            </div>
            <span class="item-price" data-am="25 ሪያል" data-ar="25 ريال">25 ሪያል</span>
        </div>
    </div>

    <!-- Cold Drinks & Water -->
    <div class="section">
        <div class="section-title" data-am="ቀዝቃዛ መጠጦች እና ውሃ" data-ar="مشروبات باردة ومياه">ቀዝቃዛ መጠጦች እና ውሃ</div>

        <div class="menu-item">
            <div class="item-info">
                <img src="https://images.unsplash.com/photo-1581006852262-e4307cf6283a?auto=format&fit=crop&w=240&q=80" alt="Malt" class="item-img">
                <span class="item-name" data-am="አልኮል የሌለው መጠጥ (ማልት)" data-ar="مشروب شعير خالي من الكحول">አልኮል የሌለው መጠጥ (ማልት)</span>
            </div>
            <span class="item-price" data-am="10 ሪያል" data-ar="10 ريال">10 ሪያል</span>
        </div>

        <div class="menu-item">
            <div class="item-info">
                <img src="https://encrypted-tbn2.gstatic.com/shopping?q=tbn:ANd9GcRBLzkXAWVFoFSs3aKI89m2b_TaQrpB7oBsN9K12YKZj62IFUAZAMBweb-xcZswnVufvDr2yR3k7S2_ipIrHxRFB9RVIEFQPCyGJZ4io5o_x00BKSAhA_crDhVkwkH3APIOm6Fhwyw&usqp=CAc" alt="Energy Drink" class="item-img">
                <span class="item-name" data-am="የኃይል ሰጪ መጠጥ" data-ar="مشروب طاقة">የኃይል ሰጪ መጠጥ</span>
            </div>
            <span class="item-price" data-am="5 ሪያል" data-ar="5 ريال">5 ሪያል</span>
        </div>

        <div class="menu-item">
            <div class="item-info">
                <img src="https://cdn.mafrservices.com/sys-master-root/h75/ha4/9400079974430/51395_main.jpg" alt="Water" class="item-img">
                <span class="item-name" data-am="ውሃ" data-ar="مياه">ውሃ</span>
            </div>
            <span class="item-price" data-am="1 ሪያል" data-ar="1 ريال">1 ሪያል</span>
        </div>
    </div>

    <footer data-am="ስለመጡ እናመሰግናለን - ሪምና ጁስ እና ካፌ" data-ar="شكراً لزيارتكم - مقهى وعصائر ريمنا">
        ስለመጡ እናመሰግናለን - ሪምና ጁስ እና ካፌ
    </footer>
</div>

<script>
    function setLang(lang) {
        const htmlTag = document.documentElement;
        const bodyTag = document.body;
        const btnAm = document.getElementById('btn-am');
        const btnAr = document.getElementById('btn-ar');

        if (lang === 'ar') {
            htmlTag.setAttribute('dir', 'rtl');
            htmlTag.setAttribute('lang', 'ar');
            bodyTag.classList.add('ar');
            btnAr.classList.add('active');
            btnAm.classList.remove('active');
        } else {
            htmlTag.setAttribute('dir', 'ltr');
            htmlTag.setAttribute('lang', 'am');
            bodyTag.classList.remove('ar');
            btnAm.classList.add('active');
            btnAr.classList.remove('active');
        }

        document.querySelectorAll('[data-' + lang + ']').forEach(el => {
            el.textContent = el.getAttribute('data-' + lang);
        });
    }
</script>

</body>
</html>
