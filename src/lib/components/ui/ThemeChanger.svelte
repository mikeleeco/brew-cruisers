<script lang="ts">


	import { theme } from '#stores/theme.js';
	import { browser } from '$app/env';
	import { onMount } from 'svelte';

	let { member = false, handleSwitch = false } = $props();

	let themes = [
		{ title: '🎾 Tennis', theme: 'tennis' },
		{ title: '🧱 Brick', theme: 'brick' },
		{ title: '🪟 Windows', theme: 'windows' },
		{ title: '🇼 Word', theme: 'word' },
		{ title: 'Ⓜ️ Metro', theme: 'metro' },
		{ title: '✉️ Letter', theme: 'letter' },
		{ title: '🪭  Luxe', theme: 'luxe' },
		{ title: '🚲 Bicycle', theme: 'bicycle' },
		{ title: '🌚  Dark', theme: 'dark' },
		{ title: '🌝  Light', theme: 'light' }
	];

	let themeOptions = $derived.by(() => {
		return member
			? themes
			: themes.filter((a) => a.theme === 'dark' | a.theme === 'light');
	});

	let selectedTheme = $state();
	onMount(() => {
		if (!handleSwitch) {
			selectedTheme = localStorage.getItem('theme');
			console.log('selectedTheme:', selectedTheme);
		} else {
			document.documentElement.setAttribute('data-theme', 'light');
		}
	});

	async function setColors(click) {
		let newTheme = click.target.getAttribute('data-set-theme');
		$theme = newTheme;
		if (newTheme) {
			document.documentElement.setAttribute('data-theme', newTheme);
			localStorage.theme = newTheme;
			selectedTheme = newTheme;
		}
	}
</script>
<div class="m-1 sm:m-2 flex flex-col p-2 gap-2">
	<span class="text-md">Select Theme</span>
	{#key $theme}
		{#each themes as i}
			<button
				class="shadow-md base bg-(--theme-color-base) hover:bg-(--theme-color-info) hover:cursor-pointer {$theme === i.theme ? 'border-2 border-primary' : 'border-2 border-transparent'}"
				data-set-theme={i.theme}
				on:click={setColors}
				disabled={$theme === i.theme}
			>
				{i.title}
			</button>
		{/each}
	{/key}
</div>
