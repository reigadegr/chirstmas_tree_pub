<script lang="ts">
    import TreeSVG from "$lib/components/TreeSVG.svelte";
    import Snow from "$lib/components/Snow.svelte";
    import Card from "$lib/components/Card.svelte";
    import BlessingCard from "$lib/components/BlessingCard.svelte"; // 引入新贺卡
    import "./christmas-tree.css";

    const year = new Date().getFullYear();
    let recipient = $state("朋友");
</script>

<main class="scene" aria-label="Christmas Tree Art">
    <!-- 背景雪花层 -->
    <Snow />

    <div class="content-wrapper">
        <!-- 左侧：贺卡列 (包含两张贺卡) -->
        <section class="cards-column">
            <Card />
        </section>

        <!-- 右侧：圣诞树 -->
        <section class="tree-section">
            <TreeSVG />
            <BlessingCard />
        </section>
    </div>
</main>

<style>
    :global(body) {
        margin: 0;
        padding: 0;
        background-color: #1a1a2e;
        color: white;
        font-family: Arial, sans-serif;
        min-height: 100vh;
        overflow-x: hidden;
    }

    .scene {
        position: relative;
        width: 100%;
        min-height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1;
    }

    /* 核心布局容器 */
    .content-wrapper {
        display: flex;
        flex-direction: row; /* 桌面端：横向排列 */
        align-items: center; /* 垂直居中对齐 */
        justify-content: center;
        gap: 60px; /* 左右两列之间的间距 */
        width: 100%;
        max-width: 1200px;
        padding: 40px 20px;
        box-sizing: border-box;
        z-index: 10;
    }

    /* 左侧：贺卡列 */
    .cards-column {
        display: flex;
        flex-direction: column; /* 在左侧内部，卡片垂直排列 */
        gap: 40px; /* 两张卡片之间的间距 */
        justify-content: center;
        flex: 1; /* 占据剩余空间，但受max-width限制 */
        max-width: 450px; /* 限制左侧列的最大宽度，防止太宽 */
    }

    /* 右侧：树 */
    .tree-section {
        display: flex;
        align-items: center;
        justify-content: center;
        flex: 1;
    }

    /*
     * 响应式处理
     * 当屏幕宽度小于 950px 时，整体改为垂直布局
     */
    @media (max-width: 950px) {
        .content-wrapper {
            flex-direction: column; /* 整体变垂直 */
            gap: 50px;
            padding-top: 80px; /* 给雪花留点顶部空间 */
        }

        .cards-column {
            width: 100%;
            max-width: 100%;
            flex-direction: column; /* 保持卡片垂直排列 */
            gap: 30px;
        }
    }
</style>
