<script setup></script>

<template>
    <button class="app-button">
        <slot></slot>
    </button>
</template>

<style scoped>
.app-button {
    width: 335px;
    height: 68px;

    background: var(--bg-button-blue);
    border: none;
    border-radius: 100px;
    padding: 16px 10px;
    cursor: pointer;

    font-weight: 400;
    font-size: 24px;
    line-height: 36px;
    color: var(--color-button);

    transition: opacity 0.3s ease;
}

.app-button:hover {
    opacity: 0.8;
}
</style>