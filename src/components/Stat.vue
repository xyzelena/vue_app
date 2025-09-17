<script setup>

const { label, stat } = defineProps({
    label: {
        type: String,
        required: true,
    },
    stat: {
        type: String,
        required: true,
    },
})

</script>

<template>
    <div class="stat">
        <div class="stat__title">{{ label }}</div>
        <div class="stat__value">{{ stat }}</div>
    </div>
</template>

<style scoped>
.stat {
    font-size: 28px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
}

.stat__title {
    font-weight: 700;
    text-transform: uppercase;
}

.stat__value {
    font-weight: 500;
}
</style>