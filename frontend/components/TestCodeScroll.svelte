<script lang="ts">
	import {onMount} from "svelte";
	import Header from "./Header.svelte";
	import Footer from "./Footer.svelte";

	// Copy the exact same logic from PackageCode.svelte
	let filesEl : HTMLElement;
	let codeViewEl : HTMLElement;

	let filesPanelHeight = "";
	let footerHeight = 0;
	let margin = 40;
	let padding = 10;
	let bottomSpace = 0;

	// This is the FIXED version - with scroll listener and NO max-height constraint
	let onScroll = () => {
		if (!filesEl) { return; }
		let filesTop = Math.max(0, filesEl.getBoundingClientRect().top);
		let scrollTopWithFooter = document.body.scrollTop + document.body.clientHeight + footerHeight + margin - padding;
		let footerSizeFiles = Math.max(bottomSpace, scrollTopWithFooter - document.body.clientHeight);

		filesPanelHeight = `calc(100vh - ${Math.floor(filesTop + footerSizeFiles)}px)`;
		// NO max-height constraint - this is the fix!
	};

	onMount(() => {
		footerHeight = document.querySelector("#app-footer")?.getBoundingClientRect().height || 0;
		onScroll();
		window.addEventListener("resize", onScroll);
		window.addEventListener("scroll", onScroll);
		return () => {
			window.removeEventListener("resize", onScroll);
			window.removeEventListener("scroll", onScroll);
		};
	});

	let selectedFile = "src/lib.mo";
	function selectFile(file: string) {
		selectedFile = file;
	}

	// Generate lots of code lines to test scrolling
	let codeLines = [];
	for (let i = 1; i <= 200; i++) {
		codeLines.push(`  // Line ${i}: Some code here to test scrolling behavior`);
	}
	let dummyCode = `module {\n${codeLines.join('\n')}\n}`;

	let files = ["src/lib.mo", "src/utils.mo", "src/types.mo", "src/helpers.mo", "mops.toml", "README.md"];
</script>

<Header></Header>

<div class="package">
	<!-- Hero section -->
	<div class="header">
		<div class="header-content">
			<div class="name">test-package</div>
			<div class="version">1.0.0 published Jan 17, 2025</div>
			<div class="description">Testing the scroll fix - the code view should be tall and scrolling should hide the hero</div>
			<div class="install">
				<div class="command-container">
					<div class="text">Install</div>
					<div class="command">mops add test-package</div>
				</div>
			</div>
		</div>
	</div>

	<!-- Tabs -->
	<div class="tabs">
		<div class="tab selected">Code</div>
		<div class="tab">Docs</div>
		<div class="tab">Readme</div>
		<div class="tab">Versions</div>
	</div>

	<!-- Body -->
	<div class="body">
		<div class="layout-wide">
			<div id="package-code" class="package-code">
				<div class="files" style:max-height={filesPanelHeight} bind:this={filesEl}>
					<div class="files-scrollable">
						{#each files as file}
							<div
								class="file"
								class:selected={selectedFile === file}
								on:click={() => selectFile(file)}
								on:keydown={(e) => e.key === "Enter" && selectFile(file)}
								tabindex="0"
								role="button"
							>
								{file}
							</div>
						{/each}
					</div>
				</div>

				<div class="middle-right">
					<div class="code-header">
						<div class="file-name"><code>{selectedFile}</code></div>
						<div class="file-size">5.2 KiB</div>
					</div>

					<div class="code-view" bind:this={codeViewEl}>
						<div class="code-view-wrap">
							<div class="line-numbers">
								{#each dummyCode.split("\n") as _line, i}
									<div class="line-number">{i + 1}</div>
								{/each}
							</div>
							<div class="content">
								<pre>{dummyCode}</pre>
							</div>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</div>

<Footer />

<style>
	/* Package layout - matches Package.svelte */
	.package {
		display: flex;
		flex-direction: column;
		align-items: center;
		margin-bottom: 20px;
	}

	.header {
		display: flex;
		justify-content: center;
		width: 100%;
		background: var(--color-secondary);
	}

	.header-content {
		width: 900px;
		padding: 20px;
		box-sizing: border-box;
	}

	.header .name {
		font-size: 35px;
		font-weight: 500;
	}

	.header .version {
		font-size: 14px;
	}

	.description {
		display: inline-block;
		margin-top: 10px;
		padding: 10px;
		border-radius: 3px;
		background: #c9cec3;
		font-size: 15px;
	}

	.install {
		display: flex;
		margin: 10px 0;
	}

	.command-container {
		display: flex;
	}

	.install .text {
		font-weight: 500;
		padding: 10px;
		background: #7c865942;
	}

	.install .command {
		display: flex;
		align-items: center;
		border: 2px solid #7c865942;
		font-family: monospace;
		font-size: 18px;
		padding: 0 11px;
	}

	.tabs {
		display: flex;
		width: 100%;
		max-width: 1280px;
		margin-top: 25px;
	}

	.tab {
		padding: 10px 20px;
		border-bottom: 1px solid var(--color-primary);
		background: white;
		font-weight: 600;
		cursor: pointer;
		flex-grow: 1;
		text-align: center;
	}

	.tab.selected {
		background: var(--color-secondary);
	}

	.body {
		display: flex;
		justify-content: center;
		margin-top: 20px;
		width: 100%;
	}

	.layout-wide {
		display: flex;
		max-width: 1280px;
		flex-grow: 1;
		min-width: 0;
	}

	/* PackageCode styles - exact copy */
	.package-code {
		display: flex;
		flex-direction: row;
		flex-grow: 1;
		min-width: 0;
	}

	.middle-right {
		display: flex;
		flex-direction: column;
		min-width: 0;
		flex-grow: 1;
		padding: 10px;
	}

	.code-header {
		display: flex;
		align-items: center;
		gap: 10px;
		padding: 8px 0;
		border-bottom: 1px solid rgb(111 111 111);
	}

	.code-header .file-name {
		font-size: 20px;
		font-weight: bold;
	}

	.code-header .file-size {
		margin-left: auto;
		font-size: 13px;
		color: gray;
	}

	.files {
		display: flex;
		position: sticky;
		top: 0;
		max-height: calc(100vh - 330px);
		width: 265px;
		flex-shrink: 0;
		background: white;
		z-index: 2;
	}

	.files-scrollable {
		overflow: auto;
		margin: 15px 0;
		flex-grow: 1;
		padding-right: 2px;
	}

	.file {
		display: block;
		padding: 6px 12px;
		color: var(--color-primary);
		cursor: pointer;
	}

	.file:hover {
		background: rgb(247, 247, 247);
	}

	.file.selected {
		background: var(--color-secondary);
		color: black;
	}

	/* THE FIX: code-view has min-height instead of max-height, and overflow-x only */
	.code-view {
		font-family: monospace;
		line-height: 1.55;
		tab-size: 4;
		overflow-x: auto;
		/* min-height ensures footer is pushed below fold like other tabs */
		min-height: 600px;
	}

	.code-view-wrap {
		display: flex;
	}

	.line-numbers {
		position: sticky;
		left: 0;
		z-index: 1;
		display: flex;
		flex-direction: column;
		align-items: flex-end;
		padding: 8px 10px;
		background: rgb(246 248 248);
		color: #8e8e8e;
		border-right: 1px solid rgb(185 185 185);
		user-select: none;
	}

	.content {
		position: relative;
		flex-grow: 1;
		padding: 8px 15px;
		white-space: pre;
		background: rgb(248 250 250);
	}

	.content pre {
		margin: 0;
	}
</style>
