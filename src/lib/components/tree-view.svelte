<script lang="ts" module>
	import * as Collapsible from '$lib/components/ui/collapsible/index.js';
	import * as Sidebar from '$lib/components/ui/sidebar/index.js';
	import ChevronRightIcon from '@lucide/svelte/icons/chevron-right';
	import { page } from '$app/state';

	// Use a type alias for recursive definition
	// eslint-disable-next-line @typescript-eslint/no-explicit-any
	type Icon = any;

	export type TreeItem = {
		title: string;
		url?: string;
		icon?: Icon;
		// eslint-disable-next-line @typescript-eslint/no-explicit-any
		rightIcon?: any;
		isActive?: boolean;
		items?: TreeItem[];
	};
</script>

<script lang="ts">
	let {
		items = [],
		label,
		class: className
	}: {
		items: TreeItem[];
		label?: string;
		class?: string;
	} = $props();

	// Helper to check if a URL is active
	function isUrlActive(url: string | undefined): boolean {
		if (!url) return false;
		return $page.url.pathname === url;
	}
</script>

{#snippet renderItem(item: TreeItem, depth: number)}
	{#if item.items && item.items.length > 0}
		<Collapsible.Root open={item.isActive} class="group/collapsible">
			<Sidebar.MenuItem>
				<Collapsible.Trigger>
					{#snippet child({ props })}
						{#if depth === 0}
							<!-- Top level folder -->
							<Sidebar.MenuButton {...props} tooltipContent={item.title} class="h-auto py-2">
								{#if item.icon}
									<item.icon class="size-4" />
								{/if}
								<span>{item.title}</span>

								{#if item.rightIcon}
									<div class="ml-auto flex items-center gap-2">
										<item.rightIcon class="size-3 text-muted-foreground" />
									</div>
								{/if}
								<!-- Moved chevron to be conditional or styled differently if needed, keeping standard for now but maybe hiding it if purely custom? 
                                     The design shows standard tree behavior but maybe no chevron on top level? 
                                     Actually design shows arrows on left for some.
                                     For this implementation, I'll keep right chevron for top level, simplified. -->
								{#if !item.rightIcon}
									<ChevronRightIcon
										class="ms-auto transition-transform duration-200 group-data-[state=open]/collapsible:rotate-90"
									/>
								{/if}
							</Sidebar.MenuButton>
						{:else}
							<!-- Nested folder -->
							<!-- To create guide lines, we need relative positioning and pseudo elements. 
                                 However, Sidebar structure is strict. 
                                 Let's add a custom class for tree styling. -->
							<div class="relative flex items-center">
								<!-- Vertical Guide Line - moved to match wider spacing -->
								<div class="absolute top-0 h-full w-px bg-sidebar-border/50"></div>
								<!-- Horizontal Connector - made longer for wider spacing -->
								<div class="absolute top-1/2 h-px w-4 bg-sidebar-border/50"></div>

								<Sidebar.MenuSubButton {...props} class="h-auto">
									<ChevronRightIcon
										class="size-3 transition-transform duration-200 group-data-[state=open]/collapsible:rotate-90"
									/>
									{#if item.icon}
										<item.icon class="size-4" />
									{/if}
									<span>{item.title}</span>
									{#if item.rightIcon}
										<item.rightIcon class="ml-auto size-3 text-muted-foreground" />
									{/if}
								</Sidebar.MenuSubButton>
							</div>
						{/if}
					{/snippet}
				</Collapsible.Trigger>
				<Collapsible.Content>
					{#if depth === 0}
						<Sidebar.MenuSub class="ml-0 border-l-0 px-0">
							{#each item.items as subItem (subItem.title)}
								{@render renderItem(subItem, depth + 1)}
							{/each}
						</Sidebar.MenuSub>
					{:else}
						<!-- Deep nesting -->
						<!-- We use a custom container to ensure lines line up -->
						<!-- Increased margin from ml-6 to ml-8 for wider indentation -->
						<div class="border-l border-sidebar-border/50">
							{#each item.items as subItem (subItem.title)}
								{@render renderItem(subItem, depth + 1)}
							{/each}
						</div>
					{/if}
				</Collapsible.Content>
			</Sidebar.MenuItem>
		</Collapsible.Root>
	{:else}
		<!-- Leaf Node -->
		{#if depth === 0}
			<Sidebar.MenuItem>
				<Sidebar.MenuButton isActive={isUrlActive(item.url)} class="h-auto">
					{#snippet child({ props })}
						<a href={item.url || '#'} {...props}>
							{#if item.icon}
								<item.icon class="size-4" />
							{/if}
							<span>{item.title}</span>
							{#if item.rightIcon}
								<item.rightIcon class="ml-auto size-3 text-muted-foreground" />
							{/if}
						</a>
					{/snippet}
				</Sidebar.MenuButton>
			</Sidebar.MenuItem>
		{:else}
			<Sidebar.MenuSubItem class="relative">
				<!-- Connector Lines for leaf -->
				{#if depth > 0}
					<!-- Moved lines further left (-20px) to give icon more breathing room -->
					<div
						class="absolute top-0 left-[-20px] h-full w-px bg-sidebar-border/50 last:h-1/2"
					></div>
					<div class="absolute top-1/2 left-[-20px] h-px w-4 bg-sidebar-border/50"></div>
				{/if}

				<Sidebar.MenuSubButton isActive={isUrlActive(item.url)} class="h-auto px-5 py-2">
					{#snippet child({ props })}
						<a href={item.url || '#'} {...props}>
							{#if item.icon}
								<item.icon class="size-4" />
							{/if}
							<span>{item.title}</span>
							{#if item.rightIcon}
								<item.rightIcon class="ml-auto size-3 text-muted-foreground" />
							{/if}
						</a>
					{/snippet}
				</Sidebar.MenuSubButton>
			</Sidebar.MenuSubItem>
		{/if}
	{/if}
{/snippet}

<Sidebar.Group class={className}>
	{#if label}
		<Sidebar.GroupLabel>{label}</Sidebar.GroupLabel>
	{/if}
	<Sidebar.Menu class="gap-1">
		{#each items as item (item.title)}
			{@render renderItem(item, 0)}
		{/each}
	</Sidebar.Menu>
</Sidebar.Group>
