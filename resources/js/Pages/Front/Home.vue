<script setup>
import { computed } from 'vue';
import { Head, Link } from '@inertiajs/vue3';

// --- Props ---
const props = defineProps({
    auth: { type: Object, required: false, default: () => ({ user: null }) },
    courses: { type: [Object, Array], required: false, default: () => [] },
});

// --- Formatters & Helpers ---
const getFallbackChar = (title) => {
    return title ? title.charAt(0).toUpperCase() : 'C';
};

// Computed list properties
const courseList = computed(() => (Array.isArray(props.courses) ? props.courses : (props.courses?.data ?? [])));

const currentYear = new Date().getFullYear();
</script>

<template>
    <!-- Dynamic Page Meta Title -->
    <Head title="Welcome | YamLMS" />

    <div class="min-h-screen overflow-x-hidden bg-[#faf9f4] font-sans text-slate-900 antialiased selection:bg-emerald-800 selection:text-white">
        <!-- Background Layer Graphics -->
        <div class="pointer-events-none fixed inset-0 -z-10 overflow-hidden">
            <div class="absolute -left-32 -top-32 h-[500px] w-[500px] rounded-full bg-emerald-100/50 blur-[120px]"></div>
            <div class="absolute right-0 top-40 h-[400px] w-[400px] rounded-full bg-amber-100/50 blur-[120px]"></div>
        </div>

        <!-- Responsive Header Element-->
        <nav class="sticky top-0 z-50 border-b border-emerald-950/10 bg-[#fffefa]/90 shadow-sm shadow-emerald-950/5 backdrop-blur-2xl">
            <div class="mx-auto max-w-7xl px-6 lg:px-8">
                <div class="flex h-[72px] items-center justify-between">
                    <!-- Platform Brand Logo Core (Replaced with Link) -->
                    <Link href="/" class="group flex items-center gap-3">
                        <div
                            class="flex h-10 w-10 items-center justify-center rounded-xl bg-gradient-to-br from-emerald-800 to-emerald-950 text-lg font-black text-amber-200 shadow-lg shadow-emerald-900/20 transition duration-300 group-hover:scale-105">
                            <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M4 5.5A2.5 2.5 0 0 1 6.5 3H20v16H6.5A2.5 2.5 0 0 0 4 21.5v-16Z" />
                                <path stroke-linecap="round" stroke-linejoin="round" d="M4 5.5v16M8 7h8M8 10h8" />
                            </svg>
                        </div>
                        <div class="leading-none">
                            <div class="text-lg font-black tracking-tight text-slate-900">
                                Yam
                                <span class="text-emerald-800">LMS</span>
                            </div>
                            <div class="mt-1 text-[9px] font-bold uppercase tracking-[0.18em] text-slate-400">Learning Platform</div>
                        </div>
                    </Link>

                    <!-- Desktop menu navigation links -->
                    <div class="hidden items-center gap-8 md:flex">
                        <a href="#services" class="text-sm font-semibold text-slate-600 transition hover:text-emerald-800">Learning</a>
                        <a href="#about" class="text-sm font-semibold text-slate-600 transition hover:text-emerald-800">About Us</a>
                        <a href="#courses" class="text-sm font-semibold text-slate-600 transition hover:text-emerald-800">Courses</a>
                        <a href="#contact" class="text-sm font-semibold text-slate-600 transition hover:text-emerald-800">Contact</a>
                    </div>

                    <!-- Desktop login and signup buttons -->
                    <div class="hidden items-center gap-3 md:flex">
                        <template v-if="auth?.user">
                            <Link
                                :href="route('dashboard')"
                                class="inline-flex items-center justify-center rounded-xl bg-emerald-800 px-5 py-2.5 text-sm font-bold text-white shadow-md shadow-emerald-900/15 transition duration-200 hover:bg-emerald-900 hover:shadow-lg active:scale-[0.98]">
                                Dashboard
                            </Link>
                        </template>

                        <template v-else>
                            <Link
                                :href="route('login')"
                                class="inline-flex items-center justify-center rounded-xl border border-slate-200 bg-white px-5 py-2.5 text-sm font-bold text-slate-700 shadow-sm transition duration-200 hover:bg-slate-50 hover:text-slate-900 active:scale-[0.98]">
                                Log In
                            </Link>

                            <Link
                                :href="route('register')"
                                class="inline-flex items-center justify-center rounded-xl bg-emerald-900 px-5 py-2.5 text-sm font-bold text-white shadow-sm transition duration-200 hover:bg-emerald-800 active:scale-[0.98]">
                                Sign Up
                            </Link>
                        </template>
                    </div>

                    <div class="flex items-center gap-2 md:hidden">
                        <template v-if="auth?.user">
                            <Link :href="route('dashboard')" class="rounded-lg bg-emerald-800 px-3 py-1.5 text-xs font-bold text-white shadow-sm active:scale-95">Dashboard</Link>
                        </template>

                        <template v-else>
                            <Link :href="route('login')" class="rounded-lg border border-slate-200 bg-white px-3 py-1.5 text-xs font-bold text-slate-700 shadow-sm transition hover:bg-slate-50">
                                Log In
                            </Link>

                            <Link :href="route('register')" class="rounded-lg bg-emerald-900 px-3 py-1.5 text-xs font-bold text-white shadow-sm transition hover:bg-emerald-800">Sign Up</Link>
                        </template>
                    </div>
                </div>
            </div>

            <!-- Mobile horizontal scrolling menu bar -->
            <div
                class="flex items-center gap-6 overflow-x-auto whitespace-nowrap border-t border-slate-100 bg-slate-50/50 px-6 py-2.5 md:hidden [scrollbar-width:none] [-ms-overflow-style:none] [&::-webkit-scrollbar]:hidden">
                <a href="#services" class="text-xs font-bold tracking-wide text-slate-500 active:text-emerald-800">Learning</a>
                <a href="#about" class="text-xs font-bold tracking-wide text-slate-500 active:text-emerald-800">About Us</a>
                <a href="#courses" class="text-xs font-bold tracking-wide text-slate-500 active:text-emerald-800">Courses</a>
                <a href="#contact" class="text-xs font-bold tracking-wide text-slate-500 active:text-emerald-800">Contact</a>
                <span class="inline-block w-4 pointer-events-none"></span>
            </div>
        </nav>

        <!-- Main Layout Header View -->
        <header id="top" class="relative isolate overflow-hidden border-b border-emerald-950/5 bg-gradient-to-br from-[#fffefa] via-[#f3f5e9] to-[#f3ead4]">
            <div class="pointer-events-none absolute -left-40 top-10 h-96 w-96 rounded-full bg-emerald-300/20 blur-3xl"></div>
            <div class="pointer-events-none absolute -right-32 bottom-0 h-[30rem] w-[30rem] rounded-full bg-amber-300/25 blur-3xl"></div>
            <div class="relative mx-auto max-w-7xl px-6 py-16 lg:px-8 lg:py-28">
                <div class="grid items-center gap-12 lg:grid-cols-12 lg:gap-16">
                    <!-- Left Copy Column Context Definition -->
                    <div class="lg:col-span-7">
                        <div
                            class="mb-6 inline-flex items-center gap-2 rounded-full border border-emerald-900/15 bg-white/80 px-4 py-2 text-xs font-bold text-emerald-900 shadow-sm shadow-emerald-900/5 backdrop-blur">
                            <span class="flex h-6 w-6 items-center justify-center rounded-full bg-amber-100 text-amber-800">
                                <svg class="h-3.5 w-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 5.5A2.5 2.5 0 0 1 6.5 3H20v16H6.5A2.5 2.5 0 0 0 4 21.5v-16Z" />
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 5.5v16M8 7h8M8 10h8" />
                                </svg>
                            </span>
                            Learning for every stage of your journey
                        </div>

                        <h1 class="max-w-4xl font-serif text-4xl font-bold leading-[1.05] tracking-[-0.04em] text-emerald-950 sm:text-6xl lg:text-7xl">
                            Learning that helps
                            <span class="block font-serif italic text-emerald-700">your team grow.</span>
                        </h1>

                        <p class="mt-6 max-w-2xl text-base leading-relaxed text-slate-600 sm:text-lg">
                            Give your team clear, practical training. YamLMS helps education, aged care, and NDIS organisations deliver courses and keep track of learning progress.
                        </p>

                        <div class="mt-8 flex flex-wrap gap-4">
                            <a
                                href="#courses"
                                class="inline-flex w-full items-center justify-center rounded-2xl bg-emerald-900 px-7 py-4 text-sm font-bold text-white shadow-xl shadow-emerald-950/20 transition duration-300 hover:-translate-y-1 hover:bg-emerald-800 hover:shadow-2xl sm:w-auto">
                                Browse courses
                                <svg class="ml-2 h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3" />
                                </svg>
                            </a>
                        </div>
                    </div>

                    <!-- Right Copy Column Visual Analytics Component Dashboard Widget -->
                    <div class="lg:col-span-5 relative w-full">
                        <div class="absolute inset-0 rotate-3 scale-[0.94] rounded-[2rem] bg-gradient-to-tr from-emerald-700 to-amber-500 opacity-20 blur-xl"></div>
                        <div class="relative overflow-hidden rounded-[1.75rem] border border-white/80 bg-[#fffefa]/95 shadow-2xl shadow-emerald-950/10 ring-1 ring-emerald-950/5 backdrop-blur-xl">
                            <!-- Visible to logged-in users / authenticated learners -->
                            <template v-if="auth?.user">
                                <div class="bg-slate-50/50 p-6">
                                    <div class="flex items-center justify-between">
                                        <div>
                                            <p class="text-[10px] font-bold uppercase tracking-wider text-emerald-800">Your learning</p>
                                            <h3 class="mt-1 text-lg font-black text-slate-900">Welcome, {{ auth.user.name || auth.user.first_name || 'Learner' }} 👋</h3>
                                        </div>
                                        <div class="flex h-9 w-9 items-center justify-center rounded-xl bg-gradient-to-br from-emerald-700 to-emerald-950 font-bold text-amber-100 shadow-sm text-sm">
                                            {{ getFallbackChar(auth.user.name || auth.user.first_name) }}
                                        </div>
                                    </div>

                                    <div class="mt-6 grid grid-cols-2 gap-2.5">
                                        <div class="rounded-xl bg-white p-3 border border-slate-100 shadow-sm text-center">
                                            <p class="text-[9px] font-bold text-slate-400 uppercase tracking-wide">Account Type</p>
                                            <p class="mt-1 text-sm font-black text-slate-900">{{ auth.user.role }}</p>
                                        </div>
                                        <div class="rounded-xl bg-white p-3 border border-slate-100 shadow-sm text-center">
                                            <p class="text-[9px] font-bold text-slate-400 uppercase tracking-wide">Courses Shown</p>
                                            <p class="mt-1 text-lg font-black text-emerald-800">{{ courseList.length }}</p>
                                        </div>
                                    </div>

                                    <div class="mt-5 rounded-xl border border-slate-100 bg-white p-4 shadow-sm text-center space-y-2.5">
                                        <p class="text-xs font-semibold text-slate-500">Signed in as {{ auth.user.email }}.</p>
                                        <Link
                                            :href="route('dashboard')"
                                            class="inline-flex w-full items-center justify-center rounded-xl bg-emerald-800 py-2.5 text-xs font-bold text-white transition hover:bg-emerald-900">
                                            Go to dashboard
                                        </Link>
                                    </div>
                                </div>
                            </template>

                            <!-- Visible to public guests / logged-out users -->
                            <template v-else>
                                <div class="p-6 space-y-5 bg-gradient-to-b from-white to-slate-50">
                                    <div class="flex items-center justify-between border-b border-emerald-950/10 pb-3">
                                        <div class="flex items-center gap-2">
                                            <div class="flex h-8 w-8 items-center justify-center rounded-lg bg-emerald-100 text-emerald-900">
                                                <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true">
                                                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 5.5A2.5 2.5 0 0 1 6.5 3H20v16H6.5A2.5 2.5 0 0 0 4 21.5v-16Z" />
                                                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 5.5v16M8 7h8M8 10h8" />
                                                </svg>
                                            </div>
                                            <span class="text-[10px] font-bold uppercase tracking-wider text-slate-600">Learning with YamLMS</span>
                                        </div>
                                        <span class="rounded-md bg-amber-100 px-2 py-0.5 text-[10px] font-bold text-amber-900">For every learner</span>
                                    </div>

                                    <div class="space-y-3">
                                        <div class="flex items-start gap-3 rounded-xl border border-emerald-950/5 bg-white/80 p-3">
                                            <div class="flex h-8 w-8 shrink-0 items-center justify-center rounded-lg bg-emerald-50 text-emerald-800">
                                                <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true">
                                                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 5.5A2.5 2.5 0 0 1 6.5 3H20v16H6.5A2.5 2.5 0 0 0 4 21.5v-16Z" />
                                                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 5.5v16M8 7h8M8 10h8" />
                                                </svg>
                                            </div>
                                            <div>
                                                <p class="text-xs font-bold text-slate-800">Learn step by step</p>
                                                <p class="mt-0.5 text-[11px] leading-relaxed text-slate-500">Work through clear, structured lessons.</p>
                                            </div>
                                        </div>
                                        <div class="flex items-start gap-3 rounded-xl border border-emerald-950/5 bg-white/80 p-3">
                                            <div class="flex h-8 w-8 shrink-0 items-center justify-center rounded-lg bg-amber-50 text-amber-800">
                                                <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true">
                                                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 19V5m0 14h16M7 15l4-4 3 2 5-6" />
                                                </svg>
                                            </div>
                                            <div>
                                                <p class="text-xs font-bold text-slate-800">See your progress</p>
                                                <p class="mt-0.5 text-[11px] leading-relaxed text-slate-500">Keep track of completed lessons and courses.</p>
                                            </div>
                                        </div>
                                        <div class="flex items-start gap-3 rounded-xl border border-emerald-950/5 bg-white/80 p-3">
                                            <div class="flex h-8 w-8 shrink-0 items-center justify-center rounded-lg bg-amber-50 text-amber-800">
                                                <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true">
                                                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 3 5 6v5c0 4.5 3 8 7 10 4-2 7-5.5 7-10V6l-7-3Z" />
                                                    <path stroke-linecap="round" stroke-linejoin="round" d="m9 12 2 2 4-4" />
                                                </svg>
                                            </div>
                                            <div>
                                                <p class="text-xs font-bold text-slate-800">Celebrate what you complete</p>
                                                <p class="mt-0.5 text-[11px] leading-relaxed text-slate-500">View your certificate when you finish a course.</p>
                                            </div>
                                        </div>
                                    </div>

                                    <div class="pt-1">
                                        <Link
                                            :href="route('register')"
                                            class="flex w-full items-center justify-center rounded-xl bg-emerald-900 py-3 text-xs font-bold text-white shadow-md transition hover:bg-emerald-800">
                                            Create your account
                                        </Link>
                                    </div>
                                </div>
                            </template>
                        </div>
                    </div>
                </div>
            </div>
        </header>

        <!-- Service Section -->
        <section id="services" class="mx-auto max-w-7xl scroll-mt-16 px-6 py-24 lg:px-8">
            <div class="mx-auto max-w-2xl text-center space-y-2">
                <h2 class="text-xs font-extrabold uppercase tracking-[0.24em] text-emerald-800">Learning, made easier</h2>
                <p class="font-serif text-3xl font-bold tracking-tight text-emerald-950 sm:text-4xl">Everything you need to support learning</p>
            </div>

            <div class="mx-auto mt-12 max-w-2xl lg:max-w-none">
                <div class="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
                    <!-- Service card index row loop 1 -->
                    <div
                        class="group relative flex flex-col items-start rounded-3xl border border-emerald-950/10 border-l-4 border-l-emerald-700 bg-[#fffefa] p-7 shadow-sm shadow-emerald-950/5 transition duration-300 hover:-translate-y-1.5 hover:shadow-xl hover:shadow-emerald-900/10">
                        <div
                            class="mb-5 flex h-12 w-12 items-center justify-center rounded-2xl bg-gradient-to-br from-emerald-50 to-amber-100 font-serif text-sm font-bold text-emerald-900 shadow-inner shadow-white transition duration-300 group-hover:from-emerald-700 group-hover:to-emerald-900 group-hover:text-amber-100">
                            01
                        </div>
                        <h3 class="text-base font-bold text-slate-900 mb-1.5">Student Dashboard</h3>
                        <p class="text-xs sm:text-sm leading-relaxed text-slate-500">See your courses, continue your lessons, and keep track of your progress in one place.</p>
                    </div>

                    <!-- Service card index row loop 2 -->
                    <div
                        class="group relative flex flex-col items-start rounded-3xl border border-emerald-950/10 border-l-4 border-l-amber-600 bg-[#fffefa] p-7 shadow-sm shadow-emerald-950/5 transition duration-300 hover:-translate-y-1.5 hover:shadow-xl hover:shadow-emerald-900/10">
                        <div
                            class="mb-5 flex h-12 w-12 items-center justify-center rounded-2xl bg-gradient-to-br from-emerald-50 to-amber-100 font-serif text-sm font-bold text-emerald-900 shadow-inner shadow-white transition duration-300 group-hover:from-emerald-700 group-hover:to-emerald-900 group-hover:text-amber-100">
                            02
                        </div>
                        <h3 class="text-base font-bold text-slate-900 mb-1.5">Admin Management</h3>
                        <p class="text-xs sm:text-sm leading-relaxed text-slate-500">Create and manage courses, enrol learners, and keep track of registrations.</p>
                    </div>

                    <!-- Service card index row loop 3 -->
                    <div
                        class="group relative flex flex-col items-start rounded-3xl border border-emerald-950/10 border-l-4 border-l-emerald-700 bg-[#fffefa] p-7 shadow-sm shadow-emerald-950/5 transition duration-300 hover:-translate-y-1.5 hover:shadow-xl hover:shadow-emerald-900/10">
                        <div
                            class="mb-5 flex h-12 w-12 items-center justify-center rounded-2xl bg-gradient-to-br from-emerald-50 to-amber-100 font-serif text-sm font-bold text-emerald-900 shadow-inner shadow-white transition duration-300 group-hover:from-emerald-700 group-hover:to-emerald-900 group-hover:text-amber-100">
                            03
                        </div>
                        <h3 class="text-base font-bold text-slate-900 mb-1.5">Course Marketplace</h3>
                        <p class="text-xs sm:text-sm leading-relaxed text-slate-500">Explore available courses and find the right training for you.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- About Section -->
        <section id="about" class="relative isolate scroll-mt-16 overflow-hidden bg-emerald-950 py-24 text-white">
            <div class="pointer-events-none absolute inset-0 bg-[radial-gradient(ellipse_at_top_right,_var(--tw-gradient-stops))] from-emerald-800/60 via-emerald-950 to-emerald-950"></div>
            <div class="pointer-events-none absolute -bottom-40 -left-20 h-96 w-96 rounded-full bg-amber-600/15 blur-3xl"></div>
            <div class="relative z-10 mx-auto max-w-7xl px-6 lg:px-8">
                <div
                    class="grid grid-cols-1 items-center gap-10 rounded-[2rem] border border-amber-100/15 bg-white/[0.04] p-8 shadow-2xl shadow-black/20 backdrop-blur sm:p-12 lg:grid-cols-2 lg:gap-24">
                    <div class="space-y-4">
                        <div class="text-xs font-bold uppercase tracking-[0.2em] text-amber-300">About YamLMS</div>
                        <h3 class="font-serif text-2xl font-bold leading-tight tracking-tight sm:text-4xl">Make learning easier to deliver and follow</h3>
                        <p class="text-slate-400 text-sm sm:text-base leading-relaxed">
                            Bring courses, lessons, and learning progress together in one place, so your team can focus on helping people learn.
                        </p>
                    </div>
                    <div class="rounded-2xl border border-amber-100/15 bg-emerald-900/40 px-7 py-8 shadow-inner shadow-white/5">
                        <div class="mb-4 text-4xl font-black leading-none text-amber-300">“</div>
                        <blockquote class="text-lg font-medium italic leading-relaxed text-slate-200 sm:text-xl">
                            "Good training should be easy to access, easy to follow, and simple to manage."
                        </blockquote>
                    </div>
                </div>
            </div>
        </section>

        <!-- Course/Marketplace Section  -->
        <section id="courses" class="mx-auto max-w-7xl scroll-mt-16 px-6 py-24 lg:px-8">
            <div class="mb-10 flex flex-col gap-3 border-b border-slate-200 pb-6 sm:flex-row sm:items-end sm:justify-between">
                <div>
                    <p class="mb-2 text-xs font-extrabold uppercase tracking-[0.24em] text-emerald-800">A place to begin</p>
                    <h2 class="font-serif text-2xl font-bold tracking-tight text-emerald-950 sm:text-3xl">Explore our courses</h2>
                </div>
                <p class="text-xs sm:text-sm font-medium text-slate-500 mt-1">Browse available courses and choose the training that suits you.</p>
            </div>

            <!-- Course grid display layout -->
            <div class="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
                <!-- Zero State Condition Handle -->
                <div v-if="!courseList || courseList.length === 0" class="col-span-full border-2 border-dashed border-slate-200 rounded-2xl p-12 text-center text-slate-400 text-sm font-semibold">
                    No courses are available right now. Please check back soon.
                </div>

                <!-- Active Course Loop Asset Node -->
                <div
                    v-else
                    v-for="course in courseList"
                    :key="course.id"
                    class="group flex flex-col justify-between overflow-hidden rounded-3xl border border-emerald-950/10 bg-[#fffefa] shadow-md shadow-emerald-950/5 transition duration-300 hover:-translate-y-1.5 hover:shadow-2xl hover:shadow-emerald-900/10">
                    <div>
                        <!-- Thumbnail Visual Banner Component -->
                        <div class="relative h-52 w-full overflow-hidden bg-gradient-to-br from-emerald-50 via-[#f3f5e9] to-amber-100/70">
                            <!-- Floating Price Badge -->
                            <div class="absolute right-4 top-4 z-10 rounded-full border border-white/30 bg-emerald-950/85 px-3 py-1.5 text-xs font-extrabold text-white shadow-lg backdrop-blur-md">
                                {{ course.price && course.price > 0 ? `$${course.price}` : 'FREE' }}
                            </div>

                            <img
                                v-if="course.image_path"
                                :src="`/storage/${course.image_path}`"
                                :alt="course.title"
                                class="h-full w-full object-cover transition-transform duration-700 group-hover:scale-105" />
                            <!-- Clean Fallback Avatar Design Layout -->
                            <div v-else class="flex h-full w-full items-center justify-center border-b border-emerald-950/5 bg-gradient-to-br from-emerald-50 to-amber-100/60">
                                <div
                                    class="relative flex h-20 w-20 items-center justify-center overflow-hidden rounded-3xl border border-white/80 bg-[#fffefa]/80 font-serif text-3xl font-bold text-emerald-800 shadow-xl shadow-emerald-900/10 backdrop-blur">
                                    <svg class="absolute h-32 w-32 text-emerald-900/5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1" aria-hidden="true">
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 5.5A2.5 2.5 0 0 1 6.5 3H20v16H6.5A2.5 2.5 0 0 0 4 21.5v-16Z" />
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 5.5v16M8 7h8M8 10h8" />
                                    </svg>
                                    <span class="relative">{{ getFallbackChar(course.title) }}</span>
                                </div>
                            </div>
                        </div>

                        <!-- Card Core Structural Info -->
                        <div class="space-y-3 p-6">
                            <h3 class="line-clamp-1 font-serif text-lg font-bold text-emerald-950 transition-colors group-hover:text-emerald-700">
                                {{ course.title || 'Untitled course' }}
                            </h3>
                            <p class="line-clamp-3 text-sm leading-relaxed text-slate-500">
                                {{ course.description || 'Course details coming soon.' }}
                            </p>
                        </div>
                    </div>

                    <!-- Enrollment action buttons -->
                    <div class="space-y-3 px-6 pb-6">
                        <!-- For logged-in users -->
                        <template v-if="auth?.user">
                            <Link
                                :href="route('dashboard')"
                                class="inline-flex w-full items-center justify-center rounded-xl bg-emerald-50 py-3 text-sm font-bold text-emerald-900 transition-all duration-200 hover:bg-emerald-800 hover:text-white active:scale-[0.98]">
                                Go to my dashboard
                            </Link>
                        </template>

                        <!-- For public guest visitors -->
                        <template v-else>
                            <Link
                                :href="route('register')"
                                class="inline-flex w-full items-center justify-center rounded-xl bg-emerald-900 py-3 text-sm font-bold text-white shadow-sm transition-all duration-200 hover:bg-emerald-800 active:scale-[0.98]">
                                Sign up to get started
                            </Link>
                        </template>
                    </div>
                </div>
            </div>
        </section>

        <!-- Contact Support Section -->
        <section id="contact" class="scroll-mt-16 border-t border-emerald-950/10 bg-gradient-to-b from-[#fffefa] to-[#f3f5e9] py-20">
            <div class="mx-auto max-w-5xl px-6 lg:px-8">
                <div
                    class="relative isolate overflow-hidden rounded-[2rem] bg-gradient-to-br from-emerald-800 via-emerald-900 to-emerald-950 px-6 py-12 text-center shadow-2xl shadow-emerald-950/20 sm:px-12 sm:py-16">
                    <div class="pointer-events-none absolute -right-20 -top-28 h-72 w-72 rounded-full border-[36px] border-amber-100/10"></div>
                    <div class="pointer-events-none absolute -bottom-36 -left-20 h-72 w-72 rounded-full bg-white/10 blur-2xl"></div>
                    <div class="relative space-y-5">
                        <h2 class="text-2xl font-extrabold tracking-tight text-white sm:text-3xl">Need training for your organisation?</h2>
                        <p class="mx-auto max-w-xl text-xs font-medium leading-relaxed text-emerald-100 sm:text-sm">
                            Get in touch with our team to discuss how YamLMS can support your organisation's training needs.
                        </p>
                        <div class="pt-2">
                            <a
                                href="mailto:support@yam-lms.com"
                                class="inline-flex items-center justify-center rounded-xl bg-amber-100 px-6 py-3 text-xs font-extrabold text-emerald-950 shadow-lg shadow-emerald-950/20 transition duration-200 hover:-translate-y-0.5 hover:bg-amber-50">
                                Email our support team
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Site footer section -->
        <footer class="border-t border-slate-200/60 bg-white py-6 text-center text-[11px] font-bold tracking-wide text-slate-400">© {{ currentYear }} YamLMS. All rights reserved.</footer>
    </div>
</template>
