<script>
    export let className = "";
</script>

<div class="card {className}">
    <!-- 左上角装饰：自定义图片 -->
    <svg
        class="corner-image"
        viewBox="0 0 100 100"
        xmlns="http://www.w3.org/2000/svg"
    >
        <path
            d="M50 20 C 35 20, 25 35, 25 50 L 20 50 L 20 60 L 80 60 L 80 50 L 75 50 C 75 35, 65 20, 50 20 Z"
            fill="#f1c40f"
        />
        <circle cx="50" cy="65" r="5" fill="#f39c12" />
        <path d="M50 75 L 50 85" stroke="#f1c40f" stroke-width="4" />
        <path
            d="M30 55 Q 20 65, 30 75"
            stroke="#f1c40f"
            stroke-width="0"
            fill="none"
        />
    </svg>

    <!-- 右上角装饰 (水平翻转) -->
    <svg
        class="corner-image corner-image-right"
        viewBox="0 0 100 100"
        xmlns="http://www.w3.org/2000/svg"
    >
        <path
            d="M50 20 C 35 20, 25 35, 25 50 L 20 50 L 20 60 L 80 60 L 80 50 L 75 50 C 75 35, 65 20, 50 20 Z"
            fill="#f1c40f"
        />
        <circle cx="50" cy="65" r="5" fill="#f39c12" />
        <path d="M50 75 L 50 85" stroke="#f1c40f" stroke-width="4" />
        <path
            d="M30 55 Q 20 65, 30 75"
            stroke="#f1c40f"
            stroke-width="0"
            fill="none"
        />
    </svg>

    <div class="content">
        <header class="card-header">Best Wishes</header>

        <div class="message-box">
            <p class="blessing-text">
                当街角的灯光亮起，圣诞悄然而至<br
                />在这个温暖的节日，想把最真挚的祝福送给你<br
                />愿你的圣诞节充满温馨与欢笑，愿新的一年平安顺遂<br
                />希望你无论经历什么，都能永远保持赤诚与坚定<br
                />愿你所求皆如愿，所行皆坦途<br
                />圣诞快乐，平安喜乐，愿你拥有一个美好的冬天！
            </p>
            <!-- 新增：落款人 -->
            <div class="signature">—— 独步苍冥</div>
        </div>
    </div>
</div>

<style>
    @import url("https://fonts.googleapis.com/css2?family=Ma+Shan+Zheng&family=Noto+Serif+SC:wght@400;700&display=swap");

    .card {
        --card-bg: #764ba2;
        --shadow-color: rgba(0, 0, 0, 0.4);

        background-color: var(--card-bg);
        width: 90vw;
        max-width: 380px;
        padding: 40px 30px;
        border-radius: 12px;
        box-shadow: 0 20px 50px var(--shadow-color);
        position: relative;
        z-index: 10;
        text-align: center;
        border: 8px solid var(--card-bg);
        outline: 1px solid rgba(255, 255, 255, 0.3);

        /* 模拟邮票边缘效果 */
        background-image:
            linear-gradient(rgba(255, 255, 255, 0.1) 2px, transparent 2px),
            linear-gradient(
                90deg,
                rgba(255, 255, 255, 0.1) 2px,
                transparent 2px
            );
        background-size: 20px 20px;
        background-position: -1px -1px;
    }

    .card-header {
        margin-bottom: 20px;
        font-family: "Ma Shan Zheng", cursive;
        font-size: 2.8rem;
        color: #fff;
        text-shadow:
            0 0 5px #f1c40f,
            0 0 10px #f1c40f;
        line-height: 1;
    }

    /* 装饰通用样式 */
    .corner-image {
        position: absolute;
        top: -15px;
        width: 80px;
        height: 80px;
        object-fit: contain;
        filter: drop-shadow(2px 2px 4px rgba(0, 0, 0, 0.3));
        z-index: 2;
    }

    /* 左边装饰 */
    .corner-image {
        left: -15px;
        animation: bounce 2.5s infinite;
    }

    /* 右边装饰：特殊处理 */
    .corner-image-right {
        right: -15px;
        left: auto;
        transform: scaleX(-1);
        animation: bounce-flipped 2.5s infinite;
    }

    .content {
        padding-top: 20px;
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 20px;
        z-index: 1;
    }

    .message-box {
        background: rgba(0, 0, 0, 0.1);
        padding: 20px;
        border-radius: 8px;
        width: 100%;
        box-sizing: border-box;
    }

    .blessing-text {
        font-family: "Ma Shan Zheng", cursive;
        font-size: 1.25rem;
        color: rgba(255, 255, 255, 0.95);
        line-height: 1.6;
        margin: 0;
        letter-spacing: 1px;
        text-align: left;
    }

    /* 新增：落款样式 */
    .signature {
        font-family: "Ma Shan Zheng", cursive; /* 书法字体 */
        font-size: 1.4rem; /* 比正文稍大 */
        color: #f1c40f; /* 金色 */
        text-align: right; /* 右对齐，像信件落款 */
        margin-top: 20px; /* 与正文拉开距离 */
        font-weight: bold;
    }

    @keyframes bounce {
        0%,
        100% {
            transform: translateY(0) rotate(0deg);
        }
        50% {
            transform: translateY(-8px) rotate(5deg);
        }
    }

    @keyframes bounce-flipped {
        0%,
        100% {
            transform: scaleX(-1) translateY(0) rotate(0deg);
        }
        50% {
            transform: scaleX(-1) translateY(-8px) rotate(-5deg);
        }
    }
</style>
