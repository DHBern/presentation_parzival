<script>
	import { Switch } from '@skeletonlabs/skeleton-svelte';
	import VerseSelector from '$lib/components/VerseSelector.svelte';
	import { base } from '$app/paths';
	import { goto } from '$app/navigation';
	import Zitierempfehlung from '$lib/components/Zitierempfehlung.svelte';

	/** @type {{data: import('./$types').PageData}} */
	let { data } = $props();

	let { thirties, verse, metadata, publisherData, loss } = $derived(data);
	// remove leading zeros in verse
	let verseNoZero = $derived(verse.replace(/^0+/, ''));
	let hyparchetypesSlider = $state(false);
	let additionsSlider = $derived(metadata?.hasAdditions);

	let prevVerseURL = $derived(
		data?.metadata?.prev
			? `${base}/verssynopse/${data?.metadata?.prev?.thirties}/${data?.metadata?.prev?.verse}`
			: ''
	);

	let nextVerseURL = $derived(
		data?.metadata?.next
			? `${base}/verssynopse/${data?.metadata?.next?.thirties}/${data?.metadata?.next?.verse}`
			: ''
	);

	/**
	 * @param { KeyboardEvent } ev
	 */
	function handleKeyDown(ev) {
		// Ignore if modifier keys are pressed
		if (ev.altKey || ev.ctrlKey || ev.metaKey || ev.shiftKey) {
			return;
		}
		if (ev.key === 'ArrowRight') {
			goto(nextVerseURL);
		}
		if (ev.key === 'ArrowLeft') {
			goto(prevVerseURL);
		}
	}

	/**
	 * @param {string[]} witnesses
	 */
	function sortedWitnesses(witnesses) {
		const nonFr = witnesses.filter((w) => !w.toLowerCase().startsWith('fr'));
		const fr = witnesses.filter((w) => w.toLowerCase().startsWith('fr')).sort();

		return [...nonFr, ...fr];
	}
</script>

<svelte:window onkeydown={handleKeyDown} />
<svelte:head>
	<title>Verssynopse - {thirties}.{verseNoZero}</title>
</svelte:head>

<div class="container mx-auto p-4 grid lg:grid-cols-[1fr_auto] justify-between gap-9">
	<div class="col-span-full flex items-baseline justify-between gap-4 flex-wrap">
		<h1 class="h1 min-w-0">Verssynopse zu {thirties}.{verseNoZero}</h1>
		<Zitierempfehlung mode="popup" />
	</div>
	<section class="lg:order-2">
		<Switch
			name="hyparchetypes-slider"
			thumbInactive="bg-surface-800"
			controlInactive="bg-surface-100"
			checked={hyparchetypesSlider}
			onCheckedChange={(e) => (hyparchetypesSlider = e.checked)}
		>
			Fassungstexte ein-/ausblenden und nach Fassungen sortieren.
		</Switch>
		{#if metadata?.hasAdditions}
			<br />
			<Switch
				name="additions-slider"
				thumbInactive="bg-surface-800"
				controlInactive="bg-surface-100"
				checked={additionsSlider}
				onCheckedChange={(e) => (additionsSlider = e.checked)}
			>
				Für diesen Vers sind Zusatzverse vorhanden: ein-/ausblenden.
			</Switch>
		{/if}
		<h2 class="h2 my-7">Zu Vers springen:</h2>
		<VerseSelector targetPath="/verssynopse" coordinates={[thirties, verse]} />
		<div class="flex justify-between">
			{#if data?.metadata?.prev}
				<a class="anchor" href={prevVerseURL}> vorheriger Vers </a>
			{/if}
			{#if data?.metadata?.next}
				<a class="anchor" href={nextVerseURL}> nächster Vers </a>
			{/if}
		</div>
	</section>
	<div class="tei-content lg:order-1">
		<table class="table-auto h-fit mb-4 w-fit">
			<thead>
				<tr>
					<th class="font-bold font-heading-token pr-4 text-left">Versziffer</th>
					<th class="font-bold font-heading-token pr-4 text-left">Handschrift</th>
					<th class="font-bold font-heading-token border-l-2 border-current pl-4 text-left"
						>Wortlaut</th
					>
				</tr>
			</thead>
			<tbody>
				{#if hyparchetypesSlider}
					{#each metadata.hyparchetypes as archetype (archetype.handle)}
						<tr>
							<td class="pr-4 py-1 font-sans">{thirties}.{verseNoZero}</td>
							<td class="pr-4 py-1 font-sans"
								><a class="anchor" href="{base}/fassungen/{thirties}">{archetype?.sigil}</a></td
							>
							{#await publisherData[archetype.handle]}
								<td class="border-l-2 border-current pl-4 py-1 font-sans"></td>
							{:then value}
								{#if value && value[0]?.content}
									<td class="border-l-2 border-current pl-4 py-1 font-sans"
										>{@html value[0]?.content}</td
									>
								{:else}
									<td class="border-l-2 border-current pl-4 py-1 font-sans"></td>
								{/if}
							{/await}
						</tr>
						{#each archetype.witnesses as witness}
							{#each publisherData[witness] ?? [] as witnessData}
								{#if witnessData?.content}
									{@const verseWithAdd = witnessData?.id.split('.').pop()}
									{#if additionsSlider || !verseWithAdd.match(/-\d/g)}
										<tr>
											<td class="pr-4 pt-2 pl-5">
												{thirties}.{verseWithAdd.replace(/^0+/, '')}
											</td>
											<td class="pr-4 pt-2 pl-5">
												<a
													class="anchor"
													href="{base}/textzeugen/{witness}/{thirties}/{verseWithAdd}"
												>
													{[...metadata.codices, ...metadata.fragments].find(
														(c) => c.handle === witness
													)?.sigil}
												</a>
											</td>
											<td class="border-l-2 border-current pl-5 pl-4 py-1">
												{@html witnessData?.content}
											</td>
										</tr>
									{/if}
								{/if}
							{/each}
						{/each}
					{/each}
				{:else}
					{#each sortedWitnesses(Object.keys(publisherData).filter((handle) => !handle.startsWith('*'))) as witness}
						{#each publisherData[witness] as witnessData}
							{#if witnessData?.content}
								{@const verseWithAdd = witnessData?.id.split('.').pop()}
								{#if additionsSlider || !verseWithAdd.match(/-\d/g)}
									<tr>
										<td class="pr-4 pt-2">
											{thirties}.{verseWithAdd.replace(/^0+/, '')}
										</td>
										<td class="pr-4 pt-2">
											<a
												class="anchor"
												href="{base}/textzeugen/{witness}/{thirties}/{verseWithAdd}"
											>
												{[...metadata.codices, ...metadata.fragments].find(
													(c) => c.handle === witness
												)?.sigil}
											</a>
										</td>
										<td class="border-l-2 border-current pl-4 py-1">
											{@html witnessData?.content}
										</td>
									</tr>
								{/if}
							{/if}
						{/each}
					{/each}
				{/if}
			</tbody>
		</table>
		{#if loss.length > 0}
			<p class="max-w-sm">
				Der Vers {thirties}.{verseNoZero} fehlt in folgenden Handschriften aufgrund eines umfangreichen
				Textausfalls (Fragmente werden für diese Auflistung nicht berücksichtigt):
				<b>{loss.join(', ')}</b>
			</p>
		{/if}
	</div>
</div>

<style global>
	.anchor {
		color: var(--color-primary-500);
		text-decoration: none;
	}
</style>
