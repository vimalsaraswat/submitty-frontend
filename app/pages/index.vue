<template>
    <div class="min-h-screen bg-white dark:bg-gray-950">
        <!-- Hero Section -->
        <UPageHero>
            <template #title>
                <div class="space-y-2">
                    <div
                        class="inline-flex items-center px-3 py-1 bg-primary-50 dark:bg-primary-900/30 rounded-full text-sm font-medium text-primary-600 dark:text-primary-400 border border-primary-200 dark:border-primary-800 mb-4"
                    >
                        <UIcon name="heroicons:sparkles" class="w-4 h-4 mr-2" />
                        Backend-as-a-Service for Forms
                    </div>
                    <div>
                        Collect, manage, and review
                        <span class="text-primary-600 dark:text-primary-400"
                            >form submissions</span
                        >
                        effortlessly
                    </div>
                </div>
            </template>

            <template #description>
                SubMitty is a lightweight backend-as-a-service for handling form
                submissions. Developers can plug it into any frontend to
                instantly store and manage form data.
            </template>

            <template #links>
                <UButton
                    size="xl"
                    color="primary"
                    class="shadow-lg hover:shadow-xl transition-shadow duration-300"
                >
                    Get Started
                </UButton>
            </template>
        </UPageHero>

        <!-- Features Section -->
        <UPageSection>
            <UPageHeader
                title="Everything you need to handle forms"
                description="No more writing repetitive backend code for forms — SubMitty handles it for you."
                class="mb-12"
            />

            <UPageGrid
                class="mt-12 grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6"
            >
                <UPageCard
                    title="Easy Form Setup"
                    description="Connect your forms in seconds with a simple endpoint URL."
                    class="hover:shadow-lg transition-shadow duration-300 bg-white dark:bg-gray-900 border border-gray-200 dark:border-gray-800"
                >
                    <div
                        class="w-12 h-12 bg-primary-100 dark:bg-primary-900/30 rounded-lg flex items-center justify-center mb-4"
                    >
                        <UIcon
                            name="heroicons:bolt"
                            class="w-6 h-6 text-primary-600 dark:text-primary-400"
                        />
                    </div>
                </UPageCard>

                <UPageCard
                    title="Real-time Tracking"
                    description="Monitor submissions as they happen with live updates."
                    class="hover:shadow-lg transition-shadow duration-300 bg-white dark:bg-gray-900 border border-gray-200 dark:border-gray-800"
                >
                    <div
                        class="w-12 h-12 bg-green-100 dark:bg-green-900/30 rounded-lg flex items-center justify-center mb-4"
                    >
                        <UIcon
                            name="heroicons:chart-bar"
                            class="w-6 h-6 text-green-600 dark:text-green-400"
                        />
                    </div>
                </UPageCard>

                <UPageCard
                    title="CSV/Excel Export"
                    description="Download your form data in popular formats for analysis."
                    class="hover:shadow-lg transition-shadow duration-300 bg-white dark:bg-gray-900 border border-gray-200 dark:border-gray-800"
                >
                    <div
                        class="w-12 h-12 bg-blue-100 dark:bg-blue-900/30 rounded-lg flex items-center justify-center mb-4"
                    >
                        <UIcon
                            name="heroicons:document-arrow-down"
                            class="w-6 h-6 text-blue-600 dark:text-blue-400"
                        />
                    </div>
                </UPageCard>

                <UPageCard
                    title="REST API Integration"
                    description="Developer-friendly REST API with webhooks support."
                    class="hover:shadow-lg transition-shadow duration-300 bg-white dark:bg-gray-900 border border-gray-200 dark:border-gray-800"
                >
                    <div
                        class="w-12 h-12 bg-purple-100 dark:bg-purple-900/30 rounded-lg flex items-center justify-center mb-4"
                    >
                        <UIcon
                            name="heroicons:code-bracket"
                            class="w-6 h-6 text-purple-600 dark:text-purple-400"
                        />
                    </div>
                </UPageCard>
            </UPageGrid>
        </UPageSection>

        <!-- Code Example Section -->
        <UPageSection class="bg-gray-50 dark:bg-gray-900/50">
            <div class="max-w-4xl mx-auto">
                <UPageHeader
                    title="Simple Integration"
                    description="Get started with just a few lines of code"
                    class="text-center mb-12"
                />

                <div class="grid md:grid-cols-2 gap-8 items-center">
                    <div>
                        <h3
                            class="text-xl font-semibold text-gray-900 dark:text-white mb-4"
                        >
                            Point your form to SubMitty
                        </h3>
                        <p class="text-gray-600 dark:text-gray-300 mb-6">
                            Simply update your form's action attribute to point
                            to your SubMitty endpoint. No server setup required.
                        </p>
                        <ul class="space-y-2">
                            <li
                                class="flex items-center text-gray-700 dark:text-gray-300"
                            >
                                <UIcon
                                    name="heroicons:check-circle"
                                    class="w-5 h-5 text-green-500 mr-3"
                                />
                                No server setup required
                            </li>
                            <li
                                class="flex items-center text-gray-700 dark:text-gray-300"
                            >
                                <UIcon
                                    name="heroicons:check-circle"
                                    class="w-5 h-5 text-green-500 mr-3"
                                />
                                Works with any frontend framework
                            </li>
                        </ul>
                    </div>

                    <div
                        class="bg-gray-900 dark:bg-gray-800 rounded-lg p-6 border border-gray-700"
                    >
                        <div class="flex items-center justify-between mb-4">
                            <div class="flex space-x-2">
                                <div class="w-3 h-3 bg-red-500 rounded-full" />
                                <div
                                    class="w-3 h-3 bg-yellow-500 rounded-full"
                                />
                                <div
                                    class="w-3 h-3 bg-green-500 rounded-full"
                                />
                            </div>
                            <span class="text-sm text-gray-400">HTML</span>
                        </div>
                        <pre
                            class="text-sm text-gray-300 overflow-x-auto"
                        ><code>&lt;form action="https://api.submitty.com/YOUR_ID"
      method="POST"&gt;
  &lt;input name="name" placeholder="Your Name" /&gt;
  &lt;input name="email" placeholder="Email" /&gt;
  &lt;textarea name="message"&gt;&lt;/textarea&gt;
  &lt;button type="submit"&gt;Send&lt;/button&gt;
&lt;/form&gt;</code></pre>
                    </div>
                </div>
            </div>
        </UPageSection>

        <!-- How It Works Section -->
        <UPageSection class="bg-gray-50 dark:bg-gray-900/50">
            <UPageHeader
                title="How it works"
                description="Get started in three simple steps"
                class="text-center mb-12"
            />

            <UPageGrid class="grid-cols-1 md:grid-cols-3 gap-8">
                <div class="text-center">
                    <div
                        class="w-16 h-16 bg-primary-500 rounded-full flex items-center justify-center mx-auto mb-4 shadow-lg"
                    >
                        <span class="text-xl font-bold text-white">1</span>
                    </div>
                    <h3
                        class="font-semibold text-lg text-gray-900 dark:text-white mb-2"
                    >
                        Create
                    </h3>
                    <p class="text-gray-600 dark:text-gray-400">
                        Sign up and create your first form endpoint.
                    </p>
                </div>

                <div class="text-center">
                    <div
                        class="w-16 h-16 bg-primary-500 rounded-full flex items-center justify-center mx-auto mb-4 shadow-lg"
                    >
                        <span class="text-xl font-bold text-white">2</span>
                    </div>
                    <h3
                        class="font-semibold text-lg text-gray-900 dark:text-white mb-2"
                    >
                        Collect
                    </h3>
                    <p class="text-gray-600 dark:text-gray-400">
                        Point your forms to SubMitty and start collecting.
                    </p>
                </div>

                <div class="text-center">
                    <div
                        class="w-16 h-16 bg-primary-500 rounded-full flex items-center justify-center mx-auto mb-4 shadow-lg"
                    >
                        <span class="text-xl font-bold text-white">3</span>
                    </div>
                    <h3
                        class="font-semibold text-lg text-gray-900 dark:text-white mb-2"
                    >
                        Review
                    </h3>
                    <p class="text-gray-600 dark:text-gray-400">
                        View and export submissions in your dashboard.
                    </p>
                </div>
            </UPageGrid>
        </UPageSection>

        <!-- Stats Section -->
        <UPageSection class="py-16">
            <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
                <div>
                    <div
                        class="text-3xl md:text-4xl font-bold text-primary-600 dark:text-primary-400 mb-1"
                    >
                        10K+
                    </div>
                    <p class="text-sm text-gray-600 dark:text-gray-400">
                        Forms Created
                    </p>
                </div>
                <div>
                    <div
                        class="text-3xl md:text-4xl font-bold text-primary-600 dark:text-primary-400 mb-1"
                    >
                        1M+
                    </div>
                    <p class="text-sm text-gray-600 dark:text-gray-400">
                        Submissions
                    </p>
                </div>
                <div>
                    <div
                        class="text-3xl md:text-4xl font-bold text-primary-600 dark:text-primary-400 mb-1"
                    >
                        99.9%
                    </div>
                    <p class="text-sm text-gray-600 dark:text-gray-400">
                        Uptime
                    </p>
                </div>
                <div>
                    <div
                        class="text-3xl md:text-4xl font-bold text-primary-600 dark:text-primary-400 mb-1"
                    >
                        &lt;100ms
                    </div>
                    <p class="text-sm text-gray-600 dark:text-gray-400">
                        Response Time
                    </p>
                </div>
            </div>
        </UPageSection>

        <!-- CTA Section -->
        <UPageCTA class="bg-primary-600 dark:bg-primary-700">
            <template #title>
                <div class="text-white">Ready to simplify your forms?</div>
            </template>
            <template #links>
                <div class="space-y-4">
                    <UButton
                        size="xl"
                        color="white"
                        class="shadow-lg hover:shadow-xl transition-shadow duration-300"
                    >
                        Start for Free
                    </UButton>
                    <p class="text-primary-100 text-sm">
                        No credit card required • Free tier includes 1,000
                        submissions/month
                    </p>
                </div>
            </template>
        </UPageCTA>

        <!-- Footer -->
        <UFooter
            class="border-t border-gray-200 dark:border-gray-800 bg-white dark:bg-gray-950"
        >
            <template #left>
                <div class="flex items-center space-x-2">
                    <div
                        class="w-8 h-8 bg-primary-500 rounded-lg flex items-center justify-center"
                    >
                        <span class="text-white font-bold text-sm">S</span>
                    </div>
                    <div
                        class="text-xl font-bold text-gray-900 dark:text-white"
                    >
                        SubMitty
                    </div>
                </div>
            </template>
            <template #right>
                <div class="text-sm text-gray-600 dark:text-gray-400">
                    © 2025 SubMitty. All rights reserved.
                </div>
            </template>
        </UFooter>
    </div>
</template>

<script setup>
useHead({
    title: "SubMitty - Collect, manage, and review form submissions effortlessly",
    meta: [
        {
            name: "description",
            content:
                "SubMitty is a lightweight backend-as-a-service for handling form submissions. Developers can plug it into any frontend to instantly store and manage form data.",
        },
        {
            name: "keywords",
            content:
                "form backend, form submissions, backend as a service, form handling, developer tools, REST API, webhooks",
        },
        {
            property: "og:title",
            content: "SubMitty - Backend-as-a-Service for Form Submissions",
        },
        {
            property: "og:description",
            content:
                "Handle form submissions effortlessly with real-time tracking, exports, and developer-friendly API. No backend coding required.",
        },
    ],
});
</script>
