<script lang="ts">
	import { page } from '$app/state';
	import { fade } from 'svelte/transition';

	type StoryCard = { image: string; alt: string };

	const slides: StoryCard[][] = [
		[
			{ image: '/images/figma/story-forest.png', alt: '치이카와 캐릭터 상품' },
			{ image: '/images/figma/story-keychain.jpg', alt: '치이카와 미니 컬렉트북 키홀더' }
		],
		[
			{ image: '/images/figma/story-keychain.jpg', alt: '치이카와 미니 컬렉트북 키홀더' },
			{ image: '/images/figma/story-forest.png', alt: '치이카와 캐릭터 상품' }
		]
	];

	let activeSlide = $state(0);
	let dragStartX: number | null = null;
	let query = $state('');
	let searchMessage = $state('');

	function moveStory(direction: number) {
		activeSlide = (activeSlide + direction + slides.length) % slides.length;
	}

	function startStoryDrag(event: PointerEvent) {
		if ((event.target as HTMLElement).closest('button')) return;
		dragStartX = event.clientX;
		(event.currentTarget as HTMLElement).setPointerCapture(event.pointerId);
	}

	function endStoryDrag(event: PointerEvent) {
		if (dragStartX === null) return;
		const distance = event.clientX - dragStartX;
		dragStartX = null;
		if (Math.abs(distance) > 48) moveStory(distance < 0 ? 1 : -1);
	}

	function searchProducts(event: SubmitEvent) {
		event.preventDefault();
		searchMessage = query.trim()
			? `“${query.trim()}” 상품의 매장 재고를 확인해 보세요.`
			: '상품명이나 캐릭터 이름을 입력해 주세요.';
	}
</script>

<svelte:head>
	<title>도토리 가챠 · 수원 행궁동 가챠샵</title>
	<meta
		name="description"
		content="도토리 가챠의 새로운 소식과 매장 위치, 입고 상품을 확인해 보세요."
	/>
	<meta property="og:type" content="website" />
	<meta property="og:title" content="도토리 가챠 · 수원 행궁동 가챠샵" />
	<meta property="og:description" content="도토리 가챠의 새로운 소식과 매장 위치, 입고 상품을 확인해 보세요." />
	<meta property="og:image" content={`${page.url.origin}/images/dotori-logo-og-square-v3.png`} />
	<meta property="og:image:type" content="image/png" />
	<meta property="og:image:width" content="1200" />
	<meta property="og:image:height" content="1200" />
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:image" content={`${page.url.origin}/images/dotori-logo-og-square-v3.png`} />
</svelte:head>

<header class="site-header">
	<div class="awning"></div>
	<img class="awning-wave" src="/images/figma/awning-wave.svg" alt="" />
	<nav class="main-nav" aria-label="주요 메뉴">
		<a href="#lineup">자주 묻는 질문</a>
		<a href="#news">입고 소식</a>
		<a class="brand" href="/" aria-label="도토리 가챠 홈">
			<img src="/images/figma/dotori-logo.svg" alt="DOTORi Gacha" />
		</a>
		<a href="#visit">오시는 길</a>
		<a href="/products">전체 상품</a>
	</nav>
</header>

<main id="top">
	<section
		class="news-section"
		id="news"
		aria-label="새로운 소식"
		onpointerdown={startStoryDrag}
		onpointerup={endStoryDrag}
		onpointercancel={() => (dragStartX = null)}
	>
		<div class="story-track" style={'transform: translateX(-' + activeSlide * 100 + 'vw)'}>
			{#each slides as slide, index}
				<div class="story-page" aria-hidden={activeSlide !== index}>
					{#each slide as story}
						<article class="story-card">
							<img class="story-image" draggable="false" in:fade={{ duration: 220 }} out:fade={{ duration: 180 }} src={story.image} alt={story.alt} />
						</article>
					{/each}
				</div>
			{/each}
		</div>
		<button class="carousel-arrow previous" aria-label="이전 소식" onclick={() => moveStory(-1)}>‹</button>
		<button class="carousel-arrow next" aria-label="다음 소식" onclick={() => moveStory(1)}>›</button>
		<div class="carousel-dots" aria-label="소식 선택">
			{#each slides as slide, index}
				<button
					class:active={activeSlide === index}
					aria-label={`${index + 1}번째 소식 보기`}
					aria-current={activeSlide === index ? 'true' : undefined}
					onclick={() => (activeSlide = index)}
				></button>
			{/each}
		</div>
	</section>

	<section class="catalog section-shell" id="lineup">
		<div class="section-heading">
			<h1>입고된 상품 검색</h1>
		</div>
		<form class="search-form" onsubmit={searchProducts}>
			<label class="sr-only" for="product-search">상품명이나 캐릭터 이름</label>
			<input id="product-search" bind:value={query} placeholder="상품명이나 캐릭터 이름으로 검색해 보세요 ex. 치이카와" />
			<button type="submit">검색</button>
		</form>
		<a class="inventory-link" href="/products">전체 상품 확인하기 <span>→</span></a>
		{#if searchMessage}<p class="search-message" aria-live="polite">{searchMessage}</p>{/if}
	</section>

	<section class="visit-section section-shell" id="visit">
		<div class="section-heading visit-heading">
			<h2>오시는 길</h2>
			<p class="eyebrow">VISIT DOTORI GACHA</p>
		</div>
		<div class="visit-card">
			<div class="floor-card">
				<img src="/images/figma/store-logo.svg" alt="" />
				<p>도토리 가챠는</p>
				<h3>한 층 아래에 있어요.</h3>
				<div class="floor-mark"><strong>B1</strong><span>지하 1층</span></div>
				<p class="floor-note">작은 캡슐 속, 나만의 취향을 만나보세요.</p>
			</div>
			<div class="store-details">
				<p class="eyebrow">STORE LOCATION</p>
				<h3>도토리 가챠</h3>
				<address>경기 수원시 팔달구 신풍로63번길 17 지하 1층</address>
				<p class="store-note">매장은 지하 1층에 있습니다.</p>
				<div class="map-links">
					<a class="naver-map" href="https://map.naver.com/p/search/%EA%B2%BD%EA%B8%B0%20%EC%88%98%EC%9B%90%EC%8B%9C%20%ED%8C%94%EB%8B%AC%EA%B5%AC%20%EC%8B%A0%ED%92%8D%EB%A1%9C63%EB%B2%88%EA%B8%B8%2017" target="_blank" rel="noreferrer">네이버 지도에서 보기 <span>↗</span></a>
					<a class="kakao-map" href="https://map.kakao.com/?q=%EA%B2%BD%EA%B8%B0%20%EC%88%98%EC%9B%90%EC%8B%9C%20%ED%8C%94%EB%8B%AC%EA%B5%AC%20%EC%8B%A0%ED%92%8D%EB%A1%9C63%EB%B2%88%EA%B8%B8%2017" target="_blank" rel="noreferrer">카카오맵에서 보기 <span>↗</span></a>
				</div>
				<p class="map-caption">지도 앱에서 상세 위치와 이동 경로를 확인해 주세요.</p>
			</div>
		</div>
	</section>
</main>

<footer class="site-footer">
	<div class="footer-top">
		<div class="footer-brand">
			<a href="/" aria-label="도토리 가챠 맨 위로"><img src="/images/figma/footer-logo.svg" alt="DOTORi Gacha" /></a>
			<p>오늘의 작은 즐거움, 도토리 가챠.</p>
		</div>
		<div class="footer-column">
			<h2>DOTORI GACHA</h2>
			<a href="/">브랜드 소개</a><a href="#lineup">자주 묻는 질문</a><a href="#news">입고 소식</a>
		</div>
		<div class="footer-column">
			<h2>CUSTOMER CARE</h2>
			<a href="#visit">이용 안내</a><a href="#visit">자주 묻는 질문</a><a href="#visit">문의하기</a>
		</div>
		<div class="footer-column">
			<h2>CONNECT</h2>
			<a href="#visit">매장 안내</a><a href="#visit">제휴 · 입점 문의</a>
		</div>
	</div>
	<div class="footer-rule"></div>
	<div class="legal-links"><a href="#terms">이용약관</a><a href="#privacy">개인정보처리방침</a><a href="#business">사업자 정보</a></div>
	<div class="business-info" id="business">
		<strong>도토리 가챠</strong>
		<p>대표자 · 사업자등록번호 · 소재지 · 연락처는 등록 예정입니다.</p>
	</div>
	<p class="copyright">© DOTORI GACHA. All rights reserved.</p>
</footer>

<style>
	:global(*) { box-sizing: border-box; }
	:global(html) { scroll-behavior: smooth; }
	:global(body) {
		margin: 0;
		background: #fff;
		color: #65484a;
		font-family: 'Noto Sans KR', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif;
		-webkit-font-smoothing: antialiased;
	}
	:global(button), :global(input) { font: inherit; }
	:global(a) { color: inherit; text-decoration: none; }
	.site-header { height: 184px; position: relative; z-index: 2; }
	.awning { position: absolute; inset: 0 0 auto; height: 168px; background: #eff1e7; }
	.awning-wave { position: absolute; top: 152px; left: 50%; width: min(100%, 1440px); height: 32px; transform: translateX(-50%); object-fit: fill; }
	.main-nav {
		position: relative; width: min(1440px, 100%); height: 168px; margin: auto;
		font-size: 16px; line-height: 1.45; font-weight: 500; color: #65484a;
	}
	.main-nav a:not(.brand) { position: absolute; top: 76px; transition: opacity .2s ease; white-space: nowrap; }
	.main-nav a:nth-child(1) { left: 112px; width: 150px; }
	.main-nav a:nth-child(2) { left: 345px; width: 150px; }
	.main-nav a:nth-child(4) { left: 988px; width: 100px; }
	.main-nav a:nth-child(5) { left: 1282px; top: 77px; width: 100px; }
	.main-nav a:not(.brand):hover, .footer-column a:hover { opacity: .65; }
	.main-nav .brand { position: absolute; left: 646px; top: 26px; width: 148px; height: 100px; }
	.brand img { width: 100%; height: 100%; object-fit: contain; }
	.news-section { height: 644px; margin-top: 30px; overflow: hidden; position: relative; cursor: grab; touch-action: pan-y; }
	.news-section:active { cursor: grabbing; }
	.story-track {
		position: absolute; left: 0; top: 0; display: flex;
		width: max-content; transition: transform .5s cubic-bezier(.2,.75,.2,1);
	}
	.story-page { width: 100vw; display: flex; justify-content: center; gap: 20px; flex: none; }
	.story-card { width: min(570px, calc((100vw - 64px) / 2)); aspect-ratio: 1; position: relative; overflow: hidden; background: #f4f0e9; flex: none; }
	.story-image { width: 100%; height: 100%; display: block; object-fit: cover; user-select: none; }
	.carousel-arrow { position: absolute; top: 263px; width: 42px; height: 44px; border: 0; border-radius: 4px; background: #fff; color: #65484a; font-size: 32px; line-height: 1; cursor: pointer; z-index: 1; }
	.carousel-arrow:hover { background: #f4f0e9; }
	.previous { left: max(16px, 7.916667vw); }
	.next { right: max(16px, 7.916667vw); }
	.carousel-dots { position: absolute; left: 50%; top: 590px; transform: translateX(-50%); display: flex; gap: 6px; }
	.carousel-dots button { display: block; width: 22px; height: 30px; border: 0; background: center / contain no-repeat url('/images/figma/dot-inactive.svg'); cursor: pointer; }
	.carousel-dots button.active { background-image: url('/images/figma/dot-active.svg'); }
	.section-shell { width: min(1280px, calc(100% - 48px)); margin-left: auto; margin-right: auto; }
	.catalog.section-shell, .visit-section.section-shell { width: min(1280px, calc(100% - 48px)); margin-left: auto; margin-right: auto; }
	.catalog { position: relative; margin-top: -24px; }
	.catalog .section-heading { height: 148px; min-height: 148px; align-items: flex-start; padding-top: 42px; }
	.catalog .eyebrow { display: none; }
	.catalog .section-heading h1 { margin: 0; color: #65484a; font-size: 44px; line-height: 1.55; font-weight: 700; letter-spacing: -.04em; }
	.section-heading { display: flex; align-items: end; justify-content: space-between; min-height: 148px; }
	.eyebrow { margin: 0; color: #9b7770; font-size: 12px; line-height: 1.6; letter-spacing: .1em; font-weight: 600; }
	.section-heading h1, .visit-heading h2 { margin: 8px 0 0; color: #65484a; font-size: 38px; letter-spacing: -.045em; line-height: 1.35; font-weight: 600; }
	.inventory-link { display: inline-flex; align-items: center; margin-top: 16px; color: #65484a; font-size: 20px; line-height: 30px; font-weight: 500; letter-spacing: -.02em; }
	.inventory-link span { margin-left: 4px; }
	.search-form { display: flex; height: 60px; border: 0; border-radius: 4px; background: #f7f5f2; overflow: hidden; }
	.search-form input { min-width: 0; flex: 1; padding: 0 24px; border: 0; outline: none; background: transparent; color: #65484a; font-size: 16px; letter-spacing: -.02em; }
	.search-form input::placeholder { color: #7c7270; opacity: 1; }
	.search-form:focus-within { outline: 1px solid #98756e; outline-offset: 1px; }
	.search-form button { width: 116px; flex: none; border: 0; background: #65484a; color: white; cursor: pointer; font-size: 16px; line-height: 1.5; font-weight: 500; letter-spacing: -.02em; }
	.search-message { margin: 12px 0 0; color: #927773; font-size: 14px; }
	.visit-section { padding-top: 0; }
	.visit-heading { height: 120px; min-height: 120px; align-items: flex-start; padding-top: 42px; }
	.visit-heading h2 { margin: 0; font-size: 44px; }
	.visit-heading .eyebrow { margin-right: 120px; }
	.visit-section { margin-top: 54px; }
	.visit-card { display: grid; grid-template-columns: 624px 600px; gap: 56px; height: 500px; }
	.floor-card { width: 624px; height: 500px; background: #eff1e7; position: relative; overflow: hidden; }
	.floor-card > img { position: absolute; left: 42px; top: 35px; width: 106.594px; height: 72px; object-fit: contain; object-position: left center; }
	.floor-card > p:not(.floor-note) { position: absolute; left: 42px; top: 146px; margin: 0; color: #65484a; font-size: 20px; line-height: 31px; font-weight: 500; }
	.floor-card h3 { position: absolute; left: 42px; top: 183px; width: max-content; margin: 0; color: #65484a; font-size: 34px; line-height: 1.55; font-weight: 700; letter-spacing: 0; white-space: nowrap; }
	.floor-mark { position: absolute; inset: 0; }
	.floor-mark strong { position: absolute; left: 38px; top: 252px; color: #65484a; font-size: 118px; line-height: 1.55; font-weight: 700; letter-spacing: 0; font-family: 'Noto Sans KR', 'Apple SD Gothic Neo', sans-serif; white-space: nowrap; }
	.floor-mark span { position: absolute; left: 224px; top: 349px; color: #65484a; font-size: 19px; line-height: 1.55; font-weight: 500; white-space: nowrap; }
	.floor-note { position: absolute; left: 42px; top: 438px; margin: 0; color: #736564; font-size: 14px; line-height: 1.55; font-weight: 400; white-space: nowrap; }
	.store-details { width: 600px; height: 500px; position: relative; padding: 0; }
	.store-details { background: #fff; }
	.store-details > .eyebrow { position: absolute; top: 12px; left: 0; color: #7c7270; font-size: 12px; line-height: 1.55; font-weight: 700; letter-spacing: 0; }
	.store-details h3 { position: absolute; left: 0; top: 49px; margin: 0; color: #65484a; font-size: 30px; line-height: 1.55; font-weight: 700; }
	.store-details address { position: absolute; left: 0; top: 120px; width: 550px; color: #65484a; font-style: normal; font-size: 22px; line-height: 1.55; font-weight: 500; }
	.store-note { position: absolute; left: 0; top: 217px; margin: 0; color: #7c7270; font-size: 15px; line-height: 1.55; font-weight: 400; }
	.map-links { position: absolute; left: 0; top: 280px; width: 550px; display: grid; gap: 16px; }
	.map-links a { height: 56px; display: flex; align-items: center; justify-content: center; border-radius: 4px; font-size: 16px; line-height: 1.55; font-weight: 500; transition: background .2s; }
	.map-links .naver-map { background: #65484a; color: #fff; border: 1px solid #65484a; }
	.map-links .naver-map:hover { background: #503738; }
	.map-links .kakao-map { background: #fff; color: #65484a; border: 1px solid #d9d1cc; }
	.map-links .kakao-map:hover { background: #f7f5f2; }
	.map-links span { margin-left: 8px; }
	.map-caption { position: absolute; left: 0; top: 438px; margin: 0; color: #7c7270; font-size: 13px; line-height: 1.55; }
	.site-footer { margin-top: 84px; padding: 52px max(calc((100vw - 1280px) / 2), 24px) 44px; min-height: 560px; background: #eff1e7; }
	.footer-top { display: grid; grid-template-columns: 600px 220px 220px 240px; gap: 0; min-height: 248px; }
	.footer-brand img { display: block; width: 148px; height: 100px; object-fit: contain; object-position: left center; }
	.footer-brand p { margin: 28px 0 0; font-size: 18px; line-height: 1.6; white-space: nowrap; }
	.footer-column { display: flex; flex-direction: column; align-items: flex-start; gap: 16px; }
	.footer-column h2 { margin: 8px 0 0; font-size: 13px; font-weight: 700; letter-spacing: .05em; }
	.footer-column a { font-size: 14px; transition: opacity .2s; }
	.footer-rule { height: 1px; background: #d8d9d0; }
	.legal-links { display: flex; gap: 28px; margin-top: 26px; font-size: 13px; }
	.business-info { margin-top: 35px; font-size: 13px; }
	.business-info strong { font-weight: 600; }
	.business-info p { margin: 9px 0 0; color: #736564; }
	.copyright { margin: 62px 0 0; color: #736564; font-size: 12px; }
	.sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0,0,0,0); white-space: nowrap; border: 0; }
	@media (max-width: 1439px) and (min-width: 1200px) {
		.main-nav { display: grid; grid-template-columns: 1fr 1fr 148px 1fr 1fr; align-items: center; }
		.main-nav a:not(.brand) { position: static; width: auto; text-align: center; }
		.main-nav .brand { position: static; width: 148px; height: 100px; justify-self: center; }
		.awning-wave { display: none; }
		.site-header::after {
			content: ''; position: absolute; z-index: 1; top: 152px; left: 50%; transform: translateX(-50%);
			width: min(100%, 576px); height: 32px;
			background: radial-gradient(ellipse 24px 16px at 24px 16px, #eff1e7 98%, transparent 100%) repeat-x;
			background-size: 48px 32px;
		}
		.story-card { width: min(570px, calc((100vw - 64px) / 2)); }
		.carousel-dots { top: calc(min(570px, calc((100vw - 64px) / 2)) + 20px); }
	}
	@media (max-width: 1199px) and (min-width: 901px) {
		.main-nav {
			display: grid; grid-template-columns: 1fr 1fr 132px 1fr 1fr;
			align-items: center; padding: 0 24px; text-align: center;
		}
		.awning-wave { display: none; }
		.site-header::after {
			content: ''; position: absolute; z-index: 1; top: 152px; left: 50%; transform: translateX(-50%);
			width: min(100%, 576px); height: 32px;
			background: radial-gradient(ellipse 24px 16px at 24px 16px, #eff1e7 98%, transparent 100%) repeat-x;
			background-size: 48px 32px;
		}
		.main-nav a:not(.brand) { position: static; width: auto; }
		.main-nav .brand { position: static; width: 120px; height: 82px; justify-self: center; }
		.news-section { height: calc(min(570px, calc((100vw - 64px) / 2)) + 74px); }
		.carousel-dots { top: calc(min(570px, calc((100vw - 64px) / 2)) + 20px); }
		.carousel-arrow { top: calc((100vw - 64px) / 4 - 22px); }
		.catalog .section-heading { height: auto; min-height: 0; padding: 20px 0 12px; }
		.catalog .section-heading h1 { font-size: 32px; }
	}
	@media (max-width: 1350px) and (min-width: 901px) {
		.visit-card { grid-template-columns: minmax(0, 1.04fr) minmax(0, 1fr); gap: clamp(24px, 4vw, 56px); }
		.floor-card, .store-details { width: 100%; }
		.store-details address, .map-links { width: 100%; }
		.footer-top { grid-template-columns: 46% 18% 18% 18%; }
	}
	@media (max-width: 900px) {
		.site-header { height: 132px; }
		.awning { height: 116px; }
		.awning-wave { display: none; }
		.site-header::after {
			content: ''; position: absolute; z-index: 1; top: 100px; left: 50%; transform: translateX(-50%);
			width: min(100%, 288px); height: 32px;
			background: radial-gradient(ellipse 24px 16px at 24px 16px, #eff1e7 98%, transparent 100%) repeat-x;
			background-size: 48px 32px;
		}
		.main-nav { height: 104px; padding: 0 20px; display: grid; grid-template-columns: 1fr 1fr 90px 1fr 1fr; align-items: center; text-align: center; font-size: 12px; }
		.main-nav a:not(.brand) { position: static; width: auto; }
		.main-nav .brand { position: static; width: 84px; height: 70px; justify-self: center; }
		.news-section { height: calc(min(570px, calc((100vw - 64px) / 2)) + 74px); }
		.story-page { gap: 16px; }
		.story-card { width: min(570px, calc((100vw - 64px) / 2)); }
		.carousel-arrow { top: calc((100vw - 64px) / 4 - 22px); }
		.carousel-dots { top: calc(min(570px, calc((100vw - 64px) / 2)) + 20px); }
		.section-heading { min-height: 125px; }
		.catalog .section-heading { height: auto; min-height: 0; padding: 18px 0 12px; }
		.section-heading h1, .visit-heading h2 { font-size: 32px; }
		.visit-heading { height: auto; min-height: 104px; padding-top: 34px; }
		.visit-heading .eyebrow { margin-right: 0; }
		.catalog.section-shell, .visit-section.section-shell { width: min(1280px, calc(100% - 48px)); margin-left: auto; margin-right: auto; }
		.visit-section { margin-top: 36px; }
		.visit-card { grid-template-columns: minmax(0, 1fr); gap: 28px; height: auto; }
		.floor-card { width: 100%; }
		.store-details { width: 100%; }
		.store-details address, .map-links { width: 100%; }
		.site-footer { padding-left: 24px; padding-right: 24px; }
		.footer-top { grid-template-columns: 1fr 1fr 1fr; row-gap: 32px; }
		.footer-brand { grid-column: 1 / -1; }
	}
	@media (max-width: 700px) {
		.site-header { height: 100px; }
		.awning { height: 88px; }
		.site-header::after {
			top: 76px; height: 24px;
			background: radial-gradient(ellipse 24px 12px at 24px 12px, #eff1e7 98%, transparent 100%) repeat-x;
			background-size: 48px 24px;
		}
		.main-nav { height: 82px; padding: 0 16px; grid-template-columns: 1fr 1fr 68px 1fr 1fr; font-size: 10px; }
		.main-nav .brand { width: 64px; height: 54px; }
		.news-section { height: calc(min(82vw, 570px) + 74px); }
		.story-page { gap: 12px; }
		.story-card { width: min(82vw, 570px); }
		.story-card:nth-child(2) { display: none; }
		.carousel-arrow { top: calc(min(41vw, 285px) - 20px); }
		.carousel-arrow { width: 36px; height: 40px; font-size: 27px; }
		.previous { left: 8px; }
		.next { right: 8px; }
		.carousel-dots { top: auto; bottom: 20px; }
		.section-shell { width: calc(100% - 36px); }
		.section-heading { min-height: 112px; gap: 12px; }
		.catalog .section-heading { height: auto; min-height: 0; padding: 14px 0 10px; }
		.catalog .section-heading h1, .visit-heading h2 { font-size: 27px; }
		.eyebrow { font-size: 9px; }
		.text-link { font-size: 12px; white-space: nowrap; }
		.search-form { height: 54px; }
		.search-form input { padding: 0 12px; font-size: 12px; }
		.search-form button { width: 74px; font-size: 13px; }
		.inventory-link { margin-top: 12px; font-size: 16px; }
		.visit-section { margin-top: 28px; }
		.visit-heading { height: auto; min-height: 88px; padding-top: 24px; }
		.visit-card { grid-template-columns: 1fr; gap: 24px; }
		.floor-card {
			width: 100%; height: auto; min-height: 0; padding: 24px;
			display: grid; grid-template-columns: 1fr; align-content: start;
		}
		.floor-card > img { position: static; width: 88px; height: 60px; margin-bottom: 16px; }
		.floor-card > p:not(.floor-note) { position: static; font-size: 15px; line-height: 1.5; }
		.floor-card h3 { position: static; width: auto; margin-top: 4px; font-size: 23px; line-height: 1.4; white-space: normal; }
		.floor-mark { position: static; display: flex; align-items: baseline; gap: 10px; margin-top: 18px; }
		.floor-mark strong, .floor-mark span { position: static; }
		.floor-mark strong { font-size: 82px; line-height: 1; }
		.floor-mark span { font-size: 15px; }
		.floor-note { position: static; margin: 14px 0 0; font-size: 12px; white-space: normal; }
		.store-details { display: flex; flex-direction: column; gap: 0; width: 100%; height: auto; padding: 0; }
		.store-details > .eyebrow { position: static; }
		.store-details h3 { position: static; margin-top: 6px; font-size: 23px; }
		.store-details address { position: static; width: auto; margin-top: 10px; font-size: 14px; line-height: 1.65; }
		.store-note { position: static; margin-top: 6px; }
		.map-links { position: static; width: 100%; margin-top: 20px; gap: 10px; }
		.map-links a { height: 56px; font-size: 14px; }
		.map-caption { position: static; margin: 12px 0 0; font-size: 12px; }
		.site-footer { margin-top: 56px; padding: 34px 18px; }
		.footer-top { grid-template-columns: 1fr 1fr; gap: 30px 12px; padding-bottom: 28px; }
		.footer-brand { grid-column: 1 / -1; }
		.footer-brand img { width: 120px; height: 78px; }
		.footer-brand p { margin-top: 12px; font-size: 15px; }
		.footer-column { gap: 12px; }
		.footer-column h2 { font-size: 11px; }
		.footer-column a { font-size: 12px; }
		.legal-links { gap: 16px; font-size: 10px; }
		.business-info { font-size: 11px; }
		.copyright { margin-top: 38px; font-size: 10px; }
	}
</style>
