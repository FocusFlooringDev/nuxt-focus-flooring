<script setup lang="ts">
// The Focus store is the "Focus Flooring" section of Envision's Ecwid store.
// Store 15518248, Focus section (category) 156562751.
const storeId = '15518248'
const focusCategoryId = '156562751'

useSeoMeta({
	title: 'Shop | Focus Flooring',
	description: 'Focus Flooring team store.'
})

// Team store: keep it out of Google search results
useHead({
	meta: [{ name: 'robots', content: 'noindex' }]
})

declare global {
	interface Window {
		ecwid_script_defer?: boolean
		ecwid_dynamic_widgets?: boolean
		xProductBrowser?: (...args: string[]) => void
		Ecwid?: { destroy?: () => void }
	}
}

const showStore = () => {
	window.xProductBrowser?.(
		'categoriesPerRow=3',
		'views=grid(20,3) list(60) table(60)',
		'categoryView=grid',
		'searchView=list',
		`defaultCategoryId=${focusCategoryId}`,
		`id=my-store-${storeId}`
	)
}

onMounted(() => {
	if (window.xProductBrowser) {
		showStore()
		return
	}
	window.ecwid_script_defer = true
	window.ecwid_dynamic_widgets = true
	const script = document.createElement('script')
	script.src = `https://app.ecwid.com/script.js?${storeId}&data_platform=code`
	script.charset = 'utf-8'
	script.onload = showStore
	document.body.appendChild(script)
})

onBeforeUnmount(() => {
	window.Ecwid?.destroy?.()
})
</script>

<template>
	<div>
		<Hero>Focus <span>store</span></Hero>
		<div class="container mx-auto py-12">
			<div :id="`my-store-${storeId}`"></div>
		</div>
	</div>
</template>
