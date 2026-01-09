<script lang="ts" module>
	import ChevronRightIcon from '@lucide/svelte/icons/chevron-right';
</script>

<script lang="ts">
	import TreeView, { type TreeItem } from '$lib/components/tree-view.svelte';
	import * as Sidebar from '$lib/components/ui/sidebar/index.js';
	import { Input } from '$lib/components/ui/input/index.js';
	import { Button } from '$lib/components/ui/button/index.js';
	import * as Sheet from '$lib/components/ui/sheet/index.js';
	import { Separator } from '$lib/components/ui/separator/index.js';
	import ArrowLeftIcon from '@lucide/svelte/icons/arrow-left';
	import BoxIcon from '@lucide/svelte/icons/box';
	import CameraIcon from '@lucide/svelte/icons/camera';
	import CheckIcon from '@lucide/svelte/icons/check';
	import DownloadIcon from '@lucide/svelte/icons/download';
	import FileIcon from '@lucide/svelte/icons/file';
	import HelpCircleIcon from '@lucide/svelte/icons/help-circle';
	import HomeIcon from '@lucide/svelte/icons/home';
	import KeyIcon from '@lucide/svelte/icons/key';
	import LayoutTemplateIcon from '@lucide/svelte/icons/layout-template';
	import LockIcon from '@lucide/svelte/icons/lock';
	import MenuIcon from '@lucide/svelte/icons/menu';
	import MousePointer2Icon from '@lucide/svelte/icons/mouse-pointer-2';
	import PlusIcon from '@lucide/svelte/icons/plus';
	import SearchIcon from '@lucide/svelte/icons/search';

	// Mock specialized icons for the tree to match design
	// The design shows: Camera, Checkbox-like things (Key?), Lights, Cube?
	// I'll reuse lucide-svelte icons.

	const items: TreeItem[] = [
		{
			title: 'Camera',
			icon: CameraIcon
		},
		{
			title: 'Key',
			icon: KeyIcon,
			items: [
				{ title: 'Key 1', icon: KeyIcon } // Mock children
			]
		},
		{
			title: 'Directional Light',
			icon: SearchIcon, // Using search as placeholder for light if standard light bulb not available or just to match generic look
			rightIcon: LockIcon
		},
		{
			title: 'Floor',
			icon: BoxIcon, // Placeholder for square
			rightIcon: LockIcon
		},
		{
			title: 'Little',
			icon: MousePointer2Icon, // Placeholder
			items: [
				{ title: 'Child 1', icon: BoxIcon, items: [{ title: 'Grandchild 1', icon: BoxIcon }] }
			]
		},
		{
			title: 'Big',
			icon: MousePointer2Icon,
			items: [{ title: 'Child 1', icon: BoxIcon }]
		}
	];

	let activeTab = $state('Objects');
</script>

<div class="flex h-screen w-full flex-col bg-background">
	<!-- Central centered card/panel for the demo -->
	<div
		class="mx-auto mt-10 flex h-[800px] w-[350px] flex-col overflow-hidden rounded-xl border bg-card shadow-xl"
	>
		<!-- Header -->
		<header class="flex h-14 items-center justify-between border-b px-4">
			<div class="flex items-center gap-4">
				<Button variant="ghost" size="icon" class="-ml-2 h-8 w-8">
					<ArrowLeftIcon class="size-4" />
				</Button>
				<div class="text-sm font-medium">Molang 3D - Copy...</div>
			</div>
			<Button variant="ghost" size="icon" class="h-8 w-8">
				<MenuIcon class="size-4" />
			</Button>
		</header>

		<!-- Tabs -->
		<div class="flex border-b">
			<button
				class="flex-1 border-b-2 px-4 py-3 text-sm font-medium transition-colors hover:text-foreground {activeTab ===
				'Objects'
					? 'border-primary text-foreground'
					: 'border-transparent text-muted-foreground'}"
				onclick={() => (activeTab = 'Objects')}
			>
				Objects
			</button>
			<button
				class="flex-1 border-b-2 px-4 py-3 text-sm font-medium transition-colors hover:text-foreground {activeTab ===
				'Assets'
					? 'border-primary text-foreground'
					: 'border-transparent text-muted-foreground'}"
				onclick={() => (activeTab = 'Assets')}
			>
				Assets
			</button>
		</div>

		{#if activeTab === 'Objects'}
			<div class="flex flex-1 flex-col overflow-hidden">
				<!-- Scenes Header -->
				<div class="flex items-center justify-between px-4 py-3">
					<div class="flex items-center gap-2 text-sm font-medium">
						Scenes
						<ChevronRightIcon class="size-4 rotate-90 text-muted-foreground" />
						<!-- Hardcoded down arrow for 'Scenes' dropdown look -->
					</div>
					<Button variant="ghost" size="icon" class="h-6 w-6">
						<PlusIcon class="size-4" />
					</Button>
				</div>

				<!-- Scene Root -->
				<div class="px-4 pb-2">
					<div class="flex items-center gap-2 text-sm">
						<CheckIcon class="size-4" />
						<span>Scene</span>
						<HomeIcon class="ml-auto size-4 text-muted-foreground" />
					</div>
				</div>

				<!-- Search -->
				<div class="px-4 py-2">
					<div class="relative">
						<SearchIcon class="absolute top-2.5 left-2.5 size-4 text-muted-foreground" />
						<Input type="search" placeholder="Search" class="w-full bg-muted/50 pl-8" />
					</div>
				</div>

				<!-- Tree Area -->
				<div class="flex-1 overflow-y-auto px-2">
					<!-- We wrap TreeView in a Sidebar Provider locally just for styling? 
                          Or just use the components assuming global styles?
                          Sidebar components usually need a SidebarProvider context.
                          Let's try wrapping just this part. -->
					<Sidebar.Provider class="min-h-0 w-full">
						<Sidebar.Root class="w-full border-none bg-transparent shadow-none" collapsible="none">
							<Sidebar.Content class="bg-transparent">
								<TreeView {items} class="px-0" />
							</Sidebar.Content>
						</Sidebar.Root>
					</Sidebar.Provider>
				</div>

				<!-- Footer Menu -->
				<div class="mt-auto border-t p-2">
					<div class="grid gap-1">
						<Button variant="ghost" class="justify-start gap-2">
							<LayoutTemplateIcon class="size-4 text-muted-foreground" />
							Templates
						</Button>
						<Button variant="ghost" class="justify-start gap-2">
							<DownloadIcon class="size-4 text-muted-foreground" />
							Import
						</Button>
						<Button variant="ghost" class="justify-start gap-2">
							<HelpCircleIcon class="size-4 text-muted-foreground" />
							Help & Feedback
						</Button>
					</div>
				</div>
			</div>
		{:else}
			<div class="flex flex-1 items-center justify-center text-muted-foreground">
				Assets Content
			</div>
		{/if}
	</div>
</div>
