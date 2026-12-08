<script lang="ts">
	import { getWeek } from 'date-fns/getWeek';
	import { onMount } from 'svelte';
	import { getPairs } from '../pairs';
	import type { PageProps } from './$types';
	import { page } from '$app/state';

	let { data }: PageProps = $props();
	let weekNumber = $state(getWeek(new Date()));

	let teamMembers: string[] = $state(data.team as string[]);
	let pairs: number[][] = $state([]);
	let newMember = $state('');
	let offset = $state(0);
	let teamId: string = '';
	let editing = $state(false);

	const tints = ['#F3D9CC', '#D7E6E1', '#E8E0CC', '#DCD9EC'];
	const tint = (n: string = ' ') => tints[(n.charCodeAt(0) + n.length) % 4];

	function weekRange(w: number) {
		const year = new Date().getFullYear();
		const jan4 = Date.UTC(year, 0, 4);
		const dow = (new Date(jan4).getUTCDay() + 6) % 7;
		const mon = new Date(jan4 - dow * 864e5 + (w - 1) * 7 * 864e5);
		const fri = new Date(mon.getTime() + 4 * 864e5);
		const month = (d: Date) => d.toLocaleString('en', { month: 'short', timeZone: 'UTC' });
		const end = month(fri) === month(mon) ? '' : month(fri) + ' ';
		return `${month(mon)} ${mon.getUTCDate()} – ${end}${fri.getUTCDate()}`;
	}

	function updatePairs() {
		pairs = getPairs(teamMembers.length, weekNumber + offset);
	}

	function incrementWeek() {
		weekNumber += 1;
		if (weekNumber > 52) {
			weekNumber = 1;
		}
		updatePairs();
	}

	function goToCurrentWeek() {
		weekNumber = getWeek(new Date());
		updatePairs();
	}

	function decrementWeek() {
		weekNumber -= 1;
		if (weekNumber < 1) {
			weekNumber = 52;
		}
		updatePairs();
	}

	onMount(() => {
		teamId = page.url.searchParams.get('id') || null;
		if (teamId !== null) {
			updatePairs();
			return;
		}
		teamMembers = page.url.searchParams.get('team')?.split(',').sort() || [];
		const offsetParam = page.url.searchParams.get('offset') || '0';
		offset = parseInt(offsetParam);
		updatePairs();
	});

	function addMember() {
		if (newMember.trim() && !teamMembers.includes(newMember.trim())) {
			teamMembers = [...teamMembers, newMember.trim()].sort();
			newMember = '';
			pairs = getPairs(teamMembers.length, weekNumber + offset);
		}
	}

	function handleEnterKey(event: KeyboardEvent) {
		if (event.key === 'Enter') {
			addMember();
		}
	}

	function removeMember(member: string) {
		teamMembers = teamMembers.filter((m) => m !== member);
		updatePairs();
	}

	async function saveTeam() {
		const res = await fetch('/api/team', {
			method: 'POST',
			body: JSON.stringify({ team: teamMembers, id: teamId })
		});
		const body = await res.json();
		const searchParams = new URLSearchParams(page.url.searchParams);
		searchParams.set('id', body.id);
		window.history.replaceState({}, '', `${page.url.pathname}?${searchParams.toString()}`);
		teamId = body.id;
	}

	function copyUrlToClipboard() {
		const url = window.location.href;
		navigator.clipboard
			.writeText(url)
			.then(() => {
				alert('URL copied to clipboard');
			})
			.catch((err) => {
				console.error('Failed to copy URL: ', err);
			});
	}
</script>

<svelte:head>
	<title>1:1 planner</title>
	<meta name="description" content="1:1 meetings" />
</svelte:head>

<div class="page">
	<div class="row">
		<div class="brand">
			<svg width="36" height="36" viewBox="0 0 36 36" aria-hidden="true"
				><circle cx="13" cy="18" r="9" fill="#B93A0E" /><circle
					cx="23"
					cy="18"
					r="9"
					fill="currentColor"
					fill-opacity=".85"
				/></svg
			>
			1:1 planner
		</div>
		<div class="row actions">
			<button class="btn" onclick={() => (editing = !editing)}>
				{editing ? 'Done' : 'Edit team'}
			</button>
			<button class="btn" onclick={copyUrlToClipboard}>Copy URL</button>
			<button class="btn primary" onclick={saveTeam}>Save team</button>
		</div>
	</div>

	<div class="row week-row">
		<div>
			<h1>Week {weekNumber + offset}</h1>
			<div class="range">{weekRange(weekNumber + offset)}</div>
		</div>
		<div class="row nav">
			<button class="btn sq" aria-label="Previous week" onclick={decrementWeek}>
				<svg
					width="20"
					height="20"
					viewBox="0 0 20 20"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
					aria-hidden="true"><path d="M12 4l-6 6 6 6" /></svg
				>
			</button>
			<button class="btn wk" onclick={goToCurrentWeek}>This week</button>
			<button class="btn sq" aria-label="Next week" onclick={incrementWeek}>
				<svg
					width="20"
					height="20"
					viewBox="0 0 20 20"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
					aria-hidden="true"><path d="M8 4l6 6-6 6" /></svg
				>
			</button>
		</div>
	</div>

	{#if pairs.length > 0}
		<ul class="pairs">
			{#each pairs as pair}
				<li class="pair">
					<div class="avatars">
						<span class="av" style="background:{tint(teamMembers[pair[0]])}"
							>{teamMembers[pair[0]]?.[0]?.toUpperCase()}</span
						>
						{#if pair[0] !== pair[1]}
							<span class="av" style="background:{tint(teamMembers[pair[1]])}"
								>{teamMembers[pair[1]]?.[0]?.toUpperCase()}</span
							>
						{/if}
					</div>
					<div>
						<div class="names">
							{#if pair[0] === pair[1]}
								{teamMembers[pair[0]]}
							{:else}
								{teamMembers[pair[0]]} &amp; {teamMembers[pair[1]]}
							{/if}
						</div>
						{#if pair[0] === pair[1]}
							<div class="note">No meeting this week</div>
						{/if}
					</div>
				</li>
			{/each}
		</ul>
	{:else}
		<div class="empty">No pairs available for this week.</div>
	{/if}

	<section class="team">
		<div class="row baseline">
			<h2>Team</h2>
			<span class="note">{teamMembers.length} people</span>
		</div>
		<ul class="chips">
			{#each teamMembers as member}
				<li class="chip">
					<span>{member}</span>
					{#if editing}
						<button aria-label="Remove {member}" onclick={() => removeMember(member)}>
							<svg
								width="14"
								height="14"
								viewBox="0 0 14 14"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								aria-hidden="true"><path d="M3 3l8 8M11 3l-8 8" /></svg
							>
						</button>
					{/if}
				</li>
			{/each}
		</ul>
		{#if editing}
			<div class="add">
				<input
					type="text"
					aria-label="Add team member"
					bind:value={newMember}
					placeholder="Add a name"
					autocomplete="off"
					onkeydown={handleEnterKey}
				/>
				<button class="btn dark" onclick={addMember}>Add</button>
			</div>
		{/if}
	</section>
</div>

<style>
	.page {
		display: flex;
		flex-direction: column;
		gap: 40px;
	}
	.row {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: space-between;
		gap: 16px;
	}
	.row.actions {
		gap: 12px;
	}
	.row.week-row {
		gap: 20px;
	}
	.row.nav {
		gap: 8px;
	}
	.row.baseline {
		align-items: baseline;
	}
	.brand {
		display: flex;
		align-items: center;
		gap: 12px;
		font-family: var(--display);
		font-weight: 700;
		font-size: 24px;
		letter-spacing: -0.01em;
	}
	.btn {
		min-height: 44px;
		padding: 0 20px;
		border-radius: 10px;
		border: 1px solid var(--line-strong);
		background: transparent;
		color: var(--ink);
		font-size: 15px;
		font-weight: 500;
		cursor: pointer;
	}
	.btn.primary {
		background: var(--accent);
		border-color: var(--accent);
		color: #fff;
		font-weight: 600;
	}
	.btn.dark {
		background: var(--ink);
		border-color: var(--ink);
		color: var(--bg);
		font-weight: 600;
	}
	.btn.wk {
		min-height: 48px;
		padding: 0 18px;
		border-radius: 12px;
		background: var(--card);
	}
	.btn.sq {
		width: 48px;
		min-height: 48px;
		padding: 0;
		display: flex;
		align-items: center;
		justify-content: center;
		border-radius: 12px;
		background: var(--card);
	}
	.range {
		font-size: 18px;
		color: var(--muted);
	}
	h1 {
		margin: 0;
		font-family: var(--display);
		font-weight: 700;
		font-size: clamp(40px, 8vw, 56px);
		line-height: 1.05;
		letter-spacing: -0.02em;
	}
	.pairs {
		list-style: none;
		margin: 0;
		padding: 0;
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(min(220px, 100%), 1fr));
		gap: 16px;
	}
	.pair {
		background: var(--card);
		border: 1px solid var(--line);
		border-radius: 16px;
		padding: 20px;
		display: flex;
		flex-direction: column;
		gap: 16px;
	}
	.avatars {
		display: flex;
		align-items: center;
	}
	.av {
		width: 44px;
		height: 44px;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		font-family: var(--display);
		font-weight: 600;
		font-size: 18px;
		color: #1b1a17;
		border: 2px solid var(--card);
	}
	.av + .av {
		margin-left: -10px;
	}
	.names {
		font-family: var(--display);
		font-weight: 600;
		font-size: 20px;
		line-height: 1.2;
	}
	.note {
		font-size: 14px;
		color: var(--muted);
	}
	.empty {
		background: var(--card);
		border: 1px dashed var(--line-strong);
		border-radius: 16px;
		padding: 32px;
		color: var(--muted);
	}
	.team {
		display: flex;
		flex-direction: column;
		gap: 16px;
		padding-top: 32px;
		border-top: 1px solid var(--line-strong);
	}
	.team h2 {
		margin: 0;
		font-family: var(--display);
		font-weight: 600;
		font-size: 22px;
	}
	.chips {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		flex-wrap: wrap;
		gap: 8px;
	}
	.chip {
		display: flex;
		align-items: center;
		gap: 4px;
		min-height: 40px;
		padding: 0 16px;
		border-radius: 999px;
		background: var(--card);
		border: 1px solid var(--line);
		font-size: 15px;
		font-weight: 500;
	}
	.chip button {
		width: 28px;
		height: 28px;
		margin-right: -10px;
		border-radius: 50%;
		border: none;
		background: transparent;
		color: var(--muted);
		cursor: pointer;
		display: flex;
		align-items: center;
		justify-content: center;
	}
	.add {
		display: flex;
		flex-wrap: wrap;
		gap: 8px;
		max-width: 420px;
	}
	.add input {
		flex: 1 1 200px;
		min-height: 44px;
		padding: 0 14px;
		border-radius: 10px;
		border: 1px solid var(--line-strong);
		background: var(--card);
		color: var(--ink);
		font-size: 15px;
	}
</style>
