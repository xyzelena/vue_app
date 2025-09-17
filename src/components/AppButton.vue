<script setup></script>

<template>
    <button class="app-button">
        <slot></slot>
    </button>
</template>

<style scoped>
.app-button {
    padding: 16px 10px;

    font-family: var(--font);
    font-size: 20px;
    font-weight: 600;
    color: var(--color-primary);

    border-radius: 10px;
    border: none;
    background: var(--gradient_main);
    cursor: pointer;
    transition: opacity 0.3s ease;

    display: flex;
    align-items: center;
    gap: 9px;
}

.app-button:hover {
    opacity: 0.8;
}
</style>