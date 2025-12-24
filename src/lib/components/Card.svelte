<script>
    export let className = "";
    let recipient = "";
    const year = new Date().getFullYear();
</script>

<div class="card {className}">
    <!-- 左上角装饰 -->
    <svg
        class="corner-image"
        viewBox="0 0 100 100"
        xmlns="http://www.w3.org/2000/svg"
    >
        <path
            d="M20,80 Q10,90 30,95 L70,95 Q90,90 80,80 Q50,85 20,80 Z"
            fill="#e74c3c"
        />
        <path d="M25,80 Q50,10 75,80 Q50,85 25,80" fill="#c0392b" />
        <circle cx="75" cy="80" r="8" fill="white" />
        <circle cx="80" cy="75" r="3" fill="white" opacity="0.8" />
    </svg>
    <!-- 新增：右上角装饰 (水平翻转) -->
    <svg
        class="corner-image corner-image-right"
        viewBox="0 0 100 100"
        xmlns="http://www.w3.org/2000/svg"
    >
        <path
            d="M20,80 Q10,90 30,95 L70,95 Q90,90 80,80 Q50,85 20,80 Z"
            fill="#e74c3c"
        />
        <path d="M25,80 Q50,10 75,80 Q50,85 25,80" fill="#c0392b" />
        <circle cx="75" cy="80" r="8" fill="white" />
        <circle cx="80" cy="75" r="3" fill="white" opacity="0.8" />
    </svg>

    <div class="content">
        <header class="card-header">Merry Christmas</header>

        <div class="greeting">
            To: <input
                type="text"
                bind:value={recipient}
                placeholder="某某"
                spellcheck="false"
            />
        </div>

        <div class="wish">圣诞节快乐！ · {year}</div>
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
        margin-bottom: 30px;
        font-family: "Ma Shan Zheng", cursive;
        font-size: 3rem;
        color: #fff;
        text-shadow:
            0 0 5px #f1c40f,
            0 0 10px #f1c40f,
            0 0 20px #d35400;
        line-height: 1;
    }

    /* 通用帽子样式 */
    .corner-image {
        position: absolute;
        top: -15px;
        width: 80px;
        height: 80px;
        object-fit: contain;
        filter: drop-shadow(2px 2px 4px rgba(0, 0, 0, 0.3));
        z-index: 2;
    }

    /* 左边帽子 */
    .corner-image {
        left: -15px;
        animation: bounce 2s infinite;
    }

    /* 右边帽子：特殊处理 */
    .corner-image-right {
        right: -15px;
        left: auto; /* 清除左边距 */
        transform: scaleX(-1); /* 水平翻转 */
        /* 使用翻转后的动画，防止 scale 被覆盖 */
        animation: bounce-flipped 2s infinite;
    }

    .content {
        padding-top: 20px;
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 20px;
        z-index: 1;
    }

    .greeting {
        font-family: "Noto Serif SC", serif;
        font-size: 1.5rem;
        color: rgba(255, 255, 255, 0.9);
        display: flex;
        align-items: baseline;
        justify-content: center;
        gap: 10px;
        margin-bottom: 10px;
    }

    .greeting input {
        border: none;
        border-bottom: 2px dashed rgba(255, 255, 255, 0.6);
        background: transparent;
        font-family: "Ma Shan Zheng", cursive;
        font-size: 2.5rem;
        color: #f1c40f;
        text-align: center;
        width: auto;
        min-width: 180px;
        max-width: 100%;
        padding: 4px 10px;
        margin-bottom: -5px;
        outline: none;
        transition: border-color 0.3s;
        line-height: 1.2;
    }

    .greeting input:focus {
        border-bottom-style: solid;
        border-bottom-color: #fff;
    }

    .greeting input::placeholder {
        color: rgba(255, 255, 255, 0.5);
        font-style: normal;
    }

    .wish {
        font-family: "Ma Shan Zheng", cursive;
        font-size: 2rem;
        font-weight: 700;
        color: #fff;
        margin: 10px 0;
        text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
        display: inline-block;
        align-self: center;
    }

    .wish::after {
        content: "❄";
        display: block;
        font-size: 1rem;
        color: #f1c40f;
        margin-top: 5px;
    }

    @keyframes bounce {
        0%,
        100% {
            transform: translateY(0);
        }
        50% {
            transform: translateY(-10px);
        }
    }

    /* 右边帽子的动画，包含 scaleX(-1) */
    @keyframes bounce-flipped {
        0%,
        100% {
            transform: scaleX(-1) translateY(0);
        }
        50% {
            transform: scaleX(-1) translateY(-10px);
        }
    }
</style>
