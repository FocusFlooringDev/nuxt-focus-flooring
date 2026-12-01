<script setup lang="ts">
// The Focus store is the "Focus Flooring" section of Envision's Ecwid store.
// Store 15518248, Focus section (category) 156562751.
const storeId = '15518248'
const focusCategoryId = '156562751'

useSeoMeta({
	title: 'Store | Focus Flooring',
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
		Ecwid?: {
			destroy?: () => void
			OnPageLoaded?: { add: (fn: (page: { type: string }) => void) => void }
		}
	}
}

// On product pages, copy the breadcrumb trail above the product (like Envision's store)
let trailHooked = false
const moveProductTrail = (page: { type: string }) => {
	const store = document.getElementById(`my-store-${storeId}`)
	store?.querySelectorAll('.focus-product-trail').forEach((el) => el.remove())
	if (page.type !== 'PRODUCT') return
	const details = store?.querySelector('.product-details')
	const trail =
		details?.querySelector('.product-details__description .ec-breadcrumbs') ??
		details?.querySelector('.ec-breadcrumbs')
	if (!details || !trail?.querySelector(`a[data-category-id='${focusCategoryId}']`)) return
	const copy = trail.cloneNode(true) as HTMLElement
	copy.classList.add('focus-product-trail')
	copy.removeAttribute('itemprop')
	details.before(copy)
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
	if (!trailHooked && window.Ecwid?.OnPageLoaded) {
		window.Ecwid.OnPageLoaded.add(moveProductTrail)
		trailHooked = true
	}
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
		<div class="store-hero">
			<NuxtImg
				src="/team/focus-team-store.jpg"
				alt=""
				aria-hidden="true"
				format="webp"
				width="2000"
				height="1500"
				class="store-hero-photo"
			/>
			<div class="container store-hero-content">
				<h1>Focus <span>store</span></h1>
			</div>
		</div>
		<div class="container mx-auto py-12">
			<div :id="`my-store-${storeId}`"></div>
		</div>
	</div>
</template>

<style>
	/* Header: team photo behind a Midnight Black overlay, darkest behind the heading */
	.store-hero {
		position: relative;
		display: flex;
		align-items: flex-end;
		height: 45vh;
		min-height: 320px;
		overflow: hidden;
		background-color: var(--midnight);
	}
	.store-hero-photo {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		object-fit: cover;
		object-position: center 20%;
	}
	.store-hero::after {
		content: '';
		position: absolute;
		inset: 0;
		background:
			linear-gradient(0deg, rgba(23, 29, 26, 0.95) 0%, rgba(23, 29, 26, 0.4) 55%, rgba(23, 29, 26, 0.25) 100%),
			linear-gradient(90deg, rgba(23, 29, 26, 0.5) 0%, rgba(23, 29, 26, 0) 60%);
	}
	@media (min-width: 1024px) {
		.store-hero {
			height: 60vh;
		}
		.store-hero-photo {
			object-position: center 38%;
		}
	}
	.store-hero-content {
		position: relative;
		z-index: 1;
		padding-bottom: 2rem;
	}

	/* Store section titles (Women, Winter...): Focus Slate instead of the site's white heading color */
	#my-store-15518248 h1 {
		color: #414042;
	}

	/* Breadcrumbs start at "Focus Flooring" instead of "Store" (same as Envision's store page) */
	#my-store-15518248 .ec-breadcrumbs:has(a[data-category-id='156562751']) a[data-category-id='0'],
	#my-store-15518248 .ec-breadcrumbs:has(a[data-category-id='156562751']) a[data-category-id='0'] + .breadcrumbs__delimiter {
		display: none !important;
	}
	#my-store-15518248 .product-details__sidebar .ec-breadcrumbs a[data-category-id='156562751'],
	#my-store-15518248 .focus-product-trail a,
	#my-store-15518248 .focus-product-trail .breadcrumbs__delimiter {
		display: inline !important;
	}
	#my-store-15518248 .focus-product-trail {
		display: block !important;
		margin-bottom: 24px;
	}
	#my-store-15518248 .focus-product-trail + .product-details .product-details__sidebar .ec-breadcrumbs {
		display: none !important;
	}
</style>
