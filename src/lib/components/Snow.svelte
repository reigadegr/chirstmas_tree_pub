<script>
    const snowflakesCount = 30;

    // 定义几个好看的颜色（冰白、淡蓝、淡紫）
    const flakeColors = ["#ffffff", "#eaf6ff", "#d4f1f9", "#e6e6fa"];

    const snowflakes = Array.from({ length: snowflakesCount }, (_, i) => ({
        id: i,
        duration: 15 - i * 0.5,
        delay: i * 0.2,
        left: Math.random() * 100,
        size: 10 + Math.random() * 20,
        opacity: 0.3 + Math.random() * 0.7,
        // 随机选取一个颜色
        color: flakeColors[Math.floor(Math.random() * flakeColors.length)],
    }));
</script>

<!-- 雪花层：固定定位，覆盖全屏 -->
<div class="snow" aria-hidden="true">
    {#each snowflakes as flake}
        <span
            class="snowflake"
            style="--duration: {flake.duration}s; --delay: {flake.delay}s; --left: {flake.left}%; --size: {flake.size}px; --opacity: {flake.opacity};"
            >❄</span
        >
    {/each}
</div>

<style>
    .snow {
        position: fixed; /* 关键修改：使用 fixed 覆盖整个视口 */
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        pointer-events: none;
        overflow: hidden;
        z-index: 9999;
    }

    .snowflake {
        position: absolute;
        top: -20px;
        left: var(--left);
        color: white;
        font-size: var(--size);
        font-family: Arial, sans-serif;
        line-height: 1;
        opacity: var(--opacity);
        animation: snowfall linear infinite;
        animation-duration: var(--duration);
        animation-delay: var(--delay);
        text-shadow: 0 0 5px rgba(255, 255, 255, 0.8);
        filter: blur(0.5px);
    }

    @keyframes snowfall {
        0% {
            top: -10px;
            opacity: 0;
            transform: translateX(0) scale(0.5);
        }
        10% {
            opacity: var(--opacity);
            transform: translateX(10px) scale(1);
        }
        90% {
            opacity: var(--opacity);
            transform: translateX(-10px) scale(1);
        }
        100% {
            top: 100vh;
            opacity: 0;
            transform: translateX(0) scale(0.5);
        }
    }
</style>
