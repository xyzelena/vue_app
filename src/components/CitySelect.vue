<script setup>
import AppButton from './AppButton.vue';
import IconLocation from '../icons/IconLocation.vue';

</script>

<template>
    <AppButton>
        <IconLocation />
        Изменить город
    </AppButton>

    <input type="text" />

    <AppButton>
        Сохранить
    </AppButton>
</template>

<style scoped></style>