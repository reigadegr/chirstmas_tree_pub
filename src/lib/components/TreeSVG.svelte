<script>
    export let className = "";
</script>

<svg
    class="tree {className}"
    viewBox="0 0 400 600"
    role="img"
    aria-label="Modern Christmas Tree"
>
    <defs>
        <linearGradient id="bgGradient" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0%" stop-color="#0b1026" />
            <stop offset="100%" stop-color="#1a1f3b" />
        </linearGradient>
        <linearGradient id="treeGradient" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0%" stop-color="#38b2ac" />
            <stop offset="50%" stop-color="#0f766e" />
            <stop offset="100%" stop-color="#0b544f" />
        </linearGradient>
        <radialGradient id="starGlow" cx="50%" cy="50%" r="60%">
            <stop offset="0%" stop-color="#ffd27d" />
            <stop offset="100%" stop-color="#ffb300" />
        </radialGradient>
        <radialGradient id="ornamentRed" cx="50%" cy="50%" r="60%">
            <stop offset="0%" stop-color="#ff8ea3" />
            <stop offset="100%" stop-color="#ff2d55" />
        </radialGradient>
        <radialGradient id="ornamentBlue" cx="50%" cy="50%" r="60%">
            <stop offset="0%" stop-color="#8fd3ff" />
            <stop offset="100%" stop-color="#1fb6ff" />
        </radialGradient>
        <radialGradient id="ornamentGold" cx="50%" cy="50%" r="60%">
            <stop offset="0%" stop-color="#ffe59a" />
            <stop offset="100%" stop-color="#f6b73c" />
        </radialGradient>
        <radialGradient id="ornamentPurple" cx="50%" cy="50%" r="60%">
            <stop offset="0%" stop-color="#d9aaff" />
            <stop offset="100%" stop-color="#a15aff" />
        </radialGradient>
        <radialGradient id="ornamentGreen" cx="50%" cy="50%" r="60%">
            <stop offset="0%" stop-color="#a3ffd0" />
            <stop offset="100%" stop-color="#30e884" />
        </radialGradient>
        <linearGradient id="trunkGradient" x1="0" y1="0" x2="1" y2="0">
            <stop offset="0%" stop-color="#755348" />
            <stop offset="50%" stop-color="#8D6E63" />
            <stop offset="100%" stop-color="#755348" />
        </linearGradient>
        <filter id="softGlow" x="-20%" y="-20%" width="140%" height="140%">
            <feGaussianBlur stdDeviation="3" result="blur" />
            <feMerge>
                <feMergeNode in="blur" />
                <feMergeNode in="SourceGraphic" />
            </feMerge>
        </filter>
    </defs>

    <!-- 背景月光椭圆 -->
    <ellipse
        cx="200"
        cy="260"
        rx="260"
        ry="220"
        fill="url(#bgGradient)"
        opacity="0.35"
    />

    <!-- 树干 -->
    <rect
        x="180"
        y="500"
        width="40"
        height="80"
        rx="10"
        fill="url(#trunkGradient)"
    />

    <!-- 三段层叠树冠，使用平滑曲线形成现代感 -->
    <g class="tree-body" filter="url(#softGlow)">
        <path
            d="M200 120 C 160 160, 120 190, 80 220 C 120 220, 160 230, 200 250 C 240 230, 280 220, 320 220 C 280 190, 240 160, 200 120 Z"
            fill="url(#treeGradient)"
        />
        <path
            d="M200 220 C 150 260, 110 300, 70 340 C 120 340, 160 355, 200 370 C 240 355, 280 340, 330 340 C 290 300, 250 260, 200 220 Z"
            fill="url(#treeGradient)"
            opacity="0.92"
        />
        <path
            d="M200 340 C 140 390, 100 440, 60 490 C 120 490, 160 505, 200 520 C 240 505, 280 490, 340 490 C 300 440, 260 390, 200 340 Z"
            fill="url(#treeGradient)"
            opacity="0.88"
        />
    </g>

    <!-- 饰品：有轻微呼吸闪烁动画 -->
    <g class="ornaments">
        <circle cx="200" cy="180" r="9" fill="url(#ornamentGold)" />
        <circle cx="140" cy="240" r="10" fill="url(#ornamentRed)" />
        <circle cx="260" cy="250" r="8" fill="url(#ornamentBlue)" />
        <circle cx="180" cy="320" r="9" fill="url(#ornamentPurple)" />
        <circle cx="230" cy="350" r="11" fill="url(#ornamentRed)" />
        <circle cx="110" cy="380" r="8" fill="url(#ornamentBlue)" />
        <circle cx="290" cy="410" r="9" fill="url(#ornamentGold)" />
        <circle cx="150" cy="440" r="10" fill="url(#ornamentGreen)" />
        <circle cx="250" cy="460" r="8" fill="url(#ornamentPurple)" />
    </g>

    <!-- 流苏灯带 -->
    <path
        d="M120 270 C 160 290, 240 290, 280 270"
        stroke="#ffd27d"
        stroke-width="2"
        fill="none"
        stroke-linecap="round"
        stroke-dasharray="4 6"
        opacity="0.8"
    />
    <path
        d="M100 360 C 150 380, 250 380, 300 360"
        stroke="#8fd3ff"
        stroke-width="2"
        fill="none"
        stroke-linecap="round"
        stroke-dasharray="4 6"
        opacity="0.7"
    />
    <path
        d="M80 450 C 150 470, 250 470, 320 450"
        stroke="#ff8ea3"
        stroke-width="2"
        fill="none"
        stroke-linecap="round"
        stroke-dasharray="4 6"
        opacity="0.6"
    />

    <!-- 顶部星星 -->
    <g class="star-group" filter="url(#softGlow)">
        <path
            d="M200 80 L212 110 L246 114 L220 134 L227 166 L200 148 L173 166 L180 134 L154 114 L188 110 Z"
            fill="url(#starGlow)"
            stroke="#ffd27d"
            stroke-width="2"
        />
    </g>
</svg>
