<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head } from '@inertiajs/vue3';

// Nhận dữ liệu 'posts' từ Controller truyền sang
defineProps({
    posts: Array
});
</script>

<template>

    <Head title="Bài viết" />

    <AuthenticatedLayout>
        <template #header>
            <h2 class="font-semibold text-xl text-gray-800 leading-tight">Bài viết của tôi</h2>
        </template>

        <div class="py-12">
            <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
                <div class="mb-4">
                    <button class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
                        + Tạo bài viết mới
                    </button>
                </div>

                <div class="bg-white overflow-hidden shadow-sm sm:rounded-lg p-6">
                    <div v-if="posts.length === 0" class="text-gray-500 text-center">
                        Chưa có bài viết nào.
                    </div>

                    <div v-else class="grid gap-4">
                        <div v-for="post in posts" :key="post.id" class="border p-4 rounded hover:bg-gray-50">
                            <h3 class="text-lg font-bold">{{ post.title }}</h3>
                            <p class="text-gray-600 truncate">{{ post.content }}</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
