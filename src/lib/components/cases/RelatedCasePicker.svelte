<script lang="ts">
	import { onMount } from 'svelte';
	import { pb, type CaseRecord } from '$lib/database';

	let {
		value = $bindable(),
		caseId,
		disabled = false
	}: {
		value: string[];
		caseId?: string;
		disabled?: boolean;
	} = $props();
	let cases = $state<CaseRecord[]>([]);
	let loading = $state(true);
	let error = $state('');
	let search = $state('');
	let searchInput: HTMLInputElement;
	function normalize(text: string) {
		return text.normalize('NFD').replace(/\p{M}/gu, '').toLowerCase();
	}
	const terms = $derived(normalize(search).trim().split(/\s+/));
	const options = $derived(
		cases.filter((item) => {
			if (item.id === caseId || value.includes(item.id)) return false;
			const text = normalize(`${item.title} ${item.case_id}`);
			return terms.every((term) => text.includes(term));
		})
	);

	async function loadCases() {
		loading = true;
		error = '';
		try {
			cases = await pb
				.collection('cases')
				.getFullList<CaseRecord>({ fields: 'id,case_id,title', sort: 'title' });
		} catch {
			error = 'Could not load available cases.';
		} finally {
			loading = false;
		}
	}
	onMount(loadCases);
</script>

<fieldset class="mt-4 space-y-3" {disabled}>
	<legend class="sr-only">Related cases</legend>
	<p class="text-sm text-base-content/60">
		Link earlier or later instances of this case already in the database.
	</p>
	{#each value as id (id)}
		<div class="flex items-center justify-between gap-3 rounded-lg border border-base-300 p-3">
			<span class="min-w-0 text-sm break-words"
				>{cases.find((item) => item.id === id)?.title ?? id}</span
			>
			<button
				class="btn text-error btn-ghost btn-sm"
				type="button"
				aria-label={`Remove related case ${cases.find((item) => item.id === id)?.title ?? id}`}
				onclick={() => (value = value.filter((item) => item !== id))}>Remove</button
			>
		</div>
	{/each}
	{#if error}
		<p role="alert" class="text-sm text-error">
			{error} <button class="link" type="button" onclick={loadCases}>Retry</button>
		</p>
	{:else if loading}
		<p class="text-sm text-base-content/60" role="status">Loading cases…</p>
	{:else}
		<label class="grid gap-1 text-sm">
			<span>Find a case by name</span>
			<input
				class="input w-full"
				type="search"
				bind:this={searchInput}
				bind:value={search}
				placeholder="Type a case name or case ID"
			/>
		</label>
		<p class="text-xs text-base-content/70" role="status">
			{!search.trim() ? 'Enter a name or ID to see matching cases.' : options.length ? `${options.length} ${options.length === 1 ? 'case' : 'cases'} available to add` : 'No matching cases.'}
		</p>
		{#if search.trim() && options.length}
			<ul class="max-h-52 overflow-y-auto rounded-lg border border-base-300">
				{#each options as item (item.id)}
					<li>
						<button type="button"
							class="flex w-full items-center justify-between gap-3 px-3 py-2 text-left hover:bg-base-200 focus-visible:outline-offset-[-2px]"
							aria-label={`Add ${item.title} (${item.case_id})`}
							onclick={() => { value = [...value, item.id]; search = ''; searchInput?.focus(); }}>
							<span class="min-w-0">
								<span class="block text-sm font-semibold break-words">{item.title}</span>
								<span class="block text-xs text-base-content/65">{item.case_id}</span>
							</span>
							<span class="text-sm font-semibold">Add</span>
						</button>
					</li>
				{/each}
			</ul>
		{/if}
	{/if}
</fieldset>
