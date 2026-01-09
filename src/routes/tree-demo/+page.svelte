<script lang="ts">
	import TreeView, { type TreeItem } from "$lib/components/tree-view.svelte";
	import * as Sidebar from "$lib/components/ui/sidebar/index.js";
	import BookOpenIcon from "@lucide/svelte/icons/book-open";
	import FrameIcon from "@lucide/svelte/icons/frame";
	import GalleryVerticalEndIcon from "@lucide/svelte/icons/gallery-vertical-end";
	import Settings2Icon from "@lucide/svelte/icons/settings-2";
	import TeamSwitcher from "$lib/components/team-switcher.svelte";
	import NavUser from "$lib/components/nav-user.svelte";

	const sampleData: TreeItem[] = [
		{
			title: "Documentation",
			url: "#",
			icon: BookOpenIcon,
			items: [
				{
					title: "Introduction",
					url: "#/intro",
				},
				{
					title: "Getting Started",
					url: "#/getting-started",
					items: [
						{
							title: "Installation",
							url: "#/getting-started/installation",
						},
						{
							title: "Project Structure",
							url: "#/getting-started/structure",
							items: [
								{
									title: "Deeply Nested 1",
									url: "#/deep-1",
								},
								{
									title: "Deeply Nested 2",
									url: "#/deep-2",
								},
							],
						},
					],
				},
			],
		},
		{
			title: "Components",
			url: "#",
			icon: FrameIcon,
			items: [
				{
					title: "Display",
					url: "#/display",
					items: [
						{
							title: "Modal",
							url: "#/modal",
						},
						{
							title: "Table",
							url: "#/table",
						},
					],
				},
			],
		},
		{
			title: "Settings",
			url: "#/settings",
			icon: Settings2Icon,
		},
	];

	const defaultTeams = [
		{
			name: "Acme Inc",
			logo: GalleryVerticalEndIcon,
			plan: "Enterprise",
		},
	];
    
    // simplified user for demo
	const defaultUser = {
		name: "Demo User",
		email: "demo@example.com",
		avatar: "",
	};
</script>

<div class="flex h-screen w-full">
	<Sidebar.Provider>
		<Sidebar.Root collapsible="icon">
			<Sidebar.Header>
				<TeamSwitcher teams={defaultTeams} />
			</Sidebar.Header>
			<Sidebar.Content>
				<TreeView items={sampleData} label="Tree Demo" />
			</Sidebar.Content>
			<Sidebar.Footer>
				<NavUser user={defaultUser} />
			</Sidebar.Footer>
			<Sidebar.Rail />
		</Sidebar.Root>
		<Sidebar.Inset>
			<header class="flex h-16 shrink-0 items-center gap-2 border-b px-4">
				<Sidebar.Trigger />
				<div class="h-4 w-px bg-slate-200 dark:bg-slate-800"></div>
				<h1 class="text-lg font-semibold">Tree View Demo</h1>
			</header>
			<div class="flex flex-1 flex-col gap-4 p-4">
				<div class="grid auto-rows-min gap-4 md:grid-cols-3">
					<div class="aspect-video rounded-xl bg-slate-100/50 dark:bg-slate-800/50"></div>
					<div class="aspect-video rounded-xl bg-slate-100/50 dark:bg-slate-800/50"></div>
					<div class="aspect-video rounded-xl bg-slate-100/50 dark:bg-slate-800/50"></div>
				</div>
				<div class="min-h-[100vh] flex-1 rounded-xl bg-slate-100/50 md:min-h-min dark:bg-slate-800/50">
                    <p class="p-4">Verify the tree in the sidebar.</p>
                </div>
			</div>
		</Sidebar.Inset>
	</Sidebar.Provider>
</div>
