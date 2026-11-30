<script lang="ts">
	import { page } from '$app/state';

	type Product = { name: string; category: string; price: string; image: string; alt: string; badge?: string };

	const products: Product[] = [
		{ name: '치이카와 숲속 친구들', category: '캐릭터 · 피규어', price: '1회 4,000원', image: '/images/figma/story-forest.png', alt: '숲속 테마 캐릭터 상품', badge: 'NEW' },
		{ name: '미니 컬렉트북 키홀더', category: '캐릭터 · 키홀더', price: '1회 5,000원', image: '/images/figma/story-keychain.jpg', alt: '미니 컬렉트북 키홀더' },
		{ name: '숲속 산책 미니 피규어', category: '캐릭터 · 피규어', price: '1회 4,000원', image: '/images/figma/story-forest-detail.jpg', alt: '숲속 산책 피규어' },
		{ name: '오늘의 베이커리 마스코트', category: '리빙 · 마스코트', price: '1회 5,000원', image: '/images/figma/story-bakery.jpg', alt: '베이커리 테마 마스코트' },
		{ name: '도토리 숲 친구들', category: '캐릭터 · 피규어', price: '1회 4,000원', image: '/images/figma/story-forest.png', alt: '도토리 숲 친구들 피규어' },
		{ name: '베이커리 미니 컬렉션', category: '리빙 · 미니어처', price: '1회 5,000원', image: '/images/figma/story-bakery.jpg', alt: '베이커리 미니어처 컬렉션', badge: '인기' }
	];
</script>

<svelte:head>
	<title>전체 상품 · 도토리 가챠</title>
	<meta name="description" content="도토리 가챠의 입고 상품을 확인해 보세요." />
	<meta property="og:type" content="website" />
	<meta property="og:title" content="전체 상품 · 도토리 가챠" />
	<meta property="og:description" content="도토리 가챠의 입고 상품을 확인해 보세요." />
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
		<a href="/#lineup">자주 묻는 질문</a>
		<a href="/#news">입고 소식</a>
		<a class="brand" href="/" aria-label="도토리 가챠 홈"><img src="/images/figma/dotori-logo.svg" alt="DOTORi Gacha" /></a>
		<a href="/#visit">오시는 길</a>
		<a href="/products" aria-current="page">전체 상품</a>
	</nav>
</header>

<main class="products-page">
	<div class="page-intro">
		<p class="eyebrow">DOTORI GACHA · LINEUP</p>
		<h1>전체 상품</h1>
		<p class="intro-copy">도토리 가챠에 준비된 작은 즐거움을 만나보세요.</p>
	</div>
	<div class="list-heading">
		<h2>입고 상품</h2>
		<p>총 <strong>{products.length}</strong>개</p>
	</div>
	<div class="product-grid">
		{#each products as product}
			<article class="product-card">
				<div class="product-image-wrap">
					<img src={product.image} alt={product.alt} />
					{#if product.badge}<span class="badge">{product.badge}</span>{/if}
				</div>
				<div class="product-info">
					<p class="category">{product.category}</p>
					<h3>{product.name}</h3>
					<p class="price">{product.price}</p>
				</div>
			</article>
		{/each}
	</div>
	<p class="stock-note">상품 이미지는 이해를 돕기 위한 예시이며, 매장 재고는 방문 전 확인해 주세요.</p>
</main>

<footer class="site-footer">
	<div class="footer-top">
		<div class="footer-brand"><a href="/" aria-label="도토리 가챠 맨 위로"><img src="/images/figma/footer-logo.svg" alt="DOTORi Gacha" /></a><p>오늘의 작은 즐거움, 도토리 가챠.</p></div>
		<div class="footer-column"><h2>DOTORI GACHA</h2><a href="/">브랜드 소개</a><a href="/#lineup">자주 묻는 질문</a><a href="/#news">입고 소식</a></div>
		<div class="footer-column"><h2>CUSTOMER CARE</h2><a href="/#visit">이용 안내</a><a href="/#visit">자주 묻는 질문</a><a href="/#visit">문의하기</a></div>
		<div class="footer-column"><h2>CONNECT</h2><a href="/#visit">매장 안내</a><a href="/#visit">제휴 · 입점 문의</a></div>
	</div>
	<div class="footer-rule"></div>
	<div class="legal-links"><a href="/#terms">이용약관</a><a href="/#privacy">개인정보처리방침</a><a href="/#business">사업자 정보</a></div>
	<div class="business-info" id="business"><strong>도토리 가챠</strong><p>대표자 · 사업자등록번호 · 소재지 · 연락처는 등록 예정입니다.</p></div>
	<p class="copyright">© DOTORI GACHA. All rights reserved.</p>
</footer>

<style>
	:global(*) { box-sizing: border-box; }
	:global(body) { margin: 0; background: #fff; color: #65484a; font-family: 'Noto Sans KR', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif; -webkit-font-smoothing: antialiased; }
	:global(a) { color: inherit; text-decoration: none; }
	.site-header { height: 184px; position: relative; z-index: 2; }
	.awning { position: absolute; inset: 0 0 auto; height: 168px; background: #eff1e7; }
	.awning-wave { position: absolute; top: 152px; left: 50%; width: min(100%, 1440px); height: 32px; transform: translateX(-50%); object-fit: fill; }
	.main-nav { position: relative; width: min(1440px, 100%); height: 168px; margin: auto; font-size: 16px; line-height: 1.45; font-weight: 500; color: #65484a; }
	.main-nav a:not(.brand) { position: absolute; top: 76px; transition: opacity .2s ease; white-space: nowrap; }
	.main-nav a:nth-child(1) { left: 112px; width: 150px; }
	.main-nav a:nth-child(2) { left: 345px; width: 150px; }
	.main-nav a:nth-child(4) { left: 988px; width: 100px; }
	.main-nav a:nth-child(5) { left: 1282px; top: 77px; width: 100px; }
	.main-nav a[aria-current="page"] { font-weight: 700; }
	.main-nav .brand { position: absolute; left: 646px; top: 26px; width: 148px; height: 100px; }
	.brand img { width: 100%; height: 100%; object-fit: contain; }
	.products-page { width: min(1280px, calc(100% - 48px)); margin: 44px auto 0; }
	.page-intro { padding: 26px 0 36px; border-bottom: 1px solid #e9e4df; }
	.eyebrow { margin: 0; color: #9b7770; font-size: 12px; letter-spacing: .1em; font-weight: 600; }
	h1 { margin: 12px 0 8px; font-size: 42px; line-height: 1.3; letter-spacing: -.045em; }
	.intro-copy { margin: 0; color: #7c7270; font-size: 16px; }
	.list-heading { display: flex; align-items: center; justify-content: space-between; padding: 32px 0 20px; }
	.list-heading h2 { margin: 0; font-size: 22px; }
	.list-heading p { margin: 0; color: #8a7c78; font-size: 14px; }
	.list-heading strong { color: #65484a; }
	.product-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 44px 24px; }
	.product-card { min-width: 0; }
	.product-image-wrap { position: relative; overflow: hidden; aspect-ratio: 1 / 1; background: #f7f5f2; }
	.product-image-wrap img { display: block; width: 100%; height: 100%; object-fit: cover; transition: transform .35s ease; }
	.product-card:hover .product-image-wrap img { transform: scale(1.03); }
	.badge { position: absolute; top: 14px; left: 14px; padding: 6px 10px; border-radius: 2px; background: #65484a; color: white; font-size: 11px; font-weight: 600; }
	.product-info { padding: 16px 2px 0; }
	.category { margin: 0 0 7px; color: #9b7770; font-size: 12px; }
	.product-info h3 { margin: 0; font-size: 17px; font-weight: 600; letter-spacing: -.02em; }
	.price { margin: 10px 0 0; color: #65484a; font-size: 14px; }
	.stock-note { margin: 36px 0 0; padding: 18px 20px; background: #f7f5f2; color: #7c7270; font-size: 13px; }
	.site-footer { margin-top: 84px; padding: 52px max(calc((100vw - 1280px) / 2), 24px) 44px; min-height: 560px; background: #eff1e7; }
	.footer-top { display: grid; grid-template-columns: 600px 220px 220px 240px; gap: 0; min-height: 248px; }
	.footer-brand img { display: block; width: 148px; height: 100px; object-fit: contain; object-position: left center; }
	.footer-brand p { margin: 28px 0 0; font-size: 18px; line-height: 1.6; white-space: nowrap; }
	.footer-column { display: flex; flex-direction: column; align-items: flex-start; gap: 16px; }
	.footer-column h2 { margin: 8px 0 0; font-size: 13px; font-weight: 700; letter-spacing: .05em; }
	.footer-column a { font-size: 14px; transition: opacity .2s; }
	.footer-column a:hover, .main-nav a:hover { opacity: .65; }
	.footer-rule { height: 1px; background: #d8d9d0; }
	.legal-links { display: flex; gap: 28px; margin-top: 26px; font-size: 13px; }
	.business-info { margin-top: 35px; font-size: 13px; }
	.business-info strong { font-weight: 600; }
	.business-info p { margin: 9px 0 0; color: #736564; }
	.copyright { margin: 62px 0 0; color: #736564; font-size: 12px; }
	@media (max-width: 1439px) and (min-width: 1200px) {
		.main-nav { display: grid; grid-template-columns: 1fr 1fr 148px 1fr 1fr; align-items: center; }
		.main-nav a:not(.brand) { position: static; width: auto; text-align: center; }
		.main-nav .brand { position: static; width: 148px; height: 100px; justify-self: center; }
		.awning-wave { display: none; }
		.site-header::after { content: ''; position: absolute; z-index: 1; top: 152px; left: 50%; transform: translateX(-50%); width: min(100%, 576px); height: 32px; background: radial-gradient(ellipse 24px 16px at 24px 16px, #eff1e7 98%, transparent 100%) repeat-x; background-size: 48px 32px; }
		.footer-top { grid-template-columns: 46% 18% 18% 18%; }
	}
	@media (max-width: 1199px) {
		.awning-wave { display: none; }
		.site-header::after { content: ''; position: absolute; z-index: 1; top: 152px; left: 50%; transform: translateX(-50%); width: min(100%, 576px); height: 32px; background: radial-gradient(ellipse 24px 16px at 24px 16px, #eff1e7 98%, transparent 100%) repeat-x; background-size: 48px 32px; }
		.main-nav { display: grid; grid-template-columns: 1fr 1fr 132px 1fr 1fr; align-items: center; padding: 0 24px; text-align: center; }
		.main-nav a:not(.brand) { position: static; width: auto; }
		.main-nav .brand { position: static; width: 120px; height: 82px; justify-self: center; }
		.footer-top { grid-template-columns: 46% 18% 18% 18%; }
	}
	@media (max-width: 900px) {
		.site-header { height: 132px; }
		.awning { height: 116px; }
		.site-header::after { top: 100px; width: min(100%, 288px); }
		.main-nav { height: 104px; padding: 0 20px; grid-template-columns: 1fr 1fr 90px 1fr 1fr; font-size: 12px; }
		.main-nav .brand { width: 84px; height: 70px; }
		.products-page { width: calc(100% - 48px); margin-top: 24px; }
		.product-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 32px 16px; }
		.site-footer { padding-left: 24px; padding-right: 24px; }
		.footer-top { grid-template-columns: 1fr 1fr 1fr; row-gap: 32px; }
		.footer-brand { grid-column: 1 / -1; }
	}
	@media (max-width: 700px) {
		.site-header { height: 100px; }
		.awning { height: 88px; }
		.site-header::after { top: 76px; height: 24px; background: radial-gradient(ellipse 24px 12px at 24px 12px, #eff1e7 98%, transparent 100%) repeat-x; background-size: 48px 24px; }
		.main-nav { height: 82px; padding: 0 16px; grid-template-columns: 1fr 1fr 68px 1fr 1fr; font-size: 10px; }
		.main-nav .brand { width: 64px; height: 54px; }
		.products-page { width: calc(100% - 36px); margin-top: 16px; }
		.page-intro { padding: 20px 0 26px; }
		h1 { font-size: 32px; }
		.intro-copy { font-size: 13px; }
		.list-heading { padding: 24px 0 14px; }
		.list-heading h2 { font-size: 18px; }
		.product-grid { gap: 24px 12px; }
		.product-info { padding-top: 11px; }
		.product-info h3 { font-size: 14px; }
		.category, .price { font-size: 11px; }
		.badge { top: 8px; left: 8px; padding: 5px 7px; font-size: 9px; }
		.stock-note { margin-top: 26px; padding: 14px; font-size: 11px; line-height: 1.6; }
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
