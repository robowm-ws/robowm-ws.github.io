<script>
	import Block from '$lib/components/Block.svelte';
	import PaperIcon from 'virtual:icons/mingcute/pdf-line';
	import GithubIcon from 'virtual:icons/mdi/github';
	import ArxivIcon from 'virtual:icons/simple-icons/arxiv';
	import Person from '$lib/components/Person.svelte';
	import NavLink from '$lib/components/NavLink.svelte';
	import Call from '../content/call.md';
	import Intro from '../content/intro.md';
	// import PaperList from '$lib/components/PaperList.svelte';
	// Invited Talks data (ordered by workshop schedule).
	// Speakers with empty title/abstract/bio are automatically hidden.
	// Fill in their fields once confirmed, or append a new speaker object.
	const invitedTalks = [
		{
		id: "kristen-grauman",
		name: "Kristen Grauman",
		affiliation: "UT Austin",
		link: "https://www.cs.utexas.edu/~grauman/",
		image: "https://www.cs.utexas.edu/~grauman/kristen.jpg",
		time: "8:30 - 9:00",
		title: "World Models Beyond the Visible",
		abstract: "Human video captures the rich interplay between actions, intentions, and changes in the physical world. In this talk, I will explore how learning from human activity video can inform the prediction of future interactions, action-conditioned dynamics, and persistent world states. I will highlight two challenges: expanding the experience from which world models can learn and retaining action consequences even as their visual evidence disappears.",
		bio: "Kristen Grauman is a Professor in the Department of Computer Science at the University of Texas at Austin. Previously, she was a Research Director at Meta FAIR. Her research in computer vision and machine learning focuses on video understanding and embodied perception. She recently led the Ego4D and Ego-Exo4D initiatives, large-scale efforts advancing first-person and ego-exo video understanding. She received her Ph.D. from MIT and is a Fellow of AAAS, IEEE, and AAAI. Her honors include the 2026 Hill Prize in AI, the 2025 PAMI Huang Prize, a Sloan Fellowship, the IJCAI Computers and Thought Award, and multiple best paper and test-of-time awards in computer vision. She has served as Associate Editor-in-Chief for PAMI and Program Chair for CVPR, NeurIPS, and ICCV."
		},
		{
		id: "jie-tan",
		name: "Jie Tan",
		affiliation: "Google DeepMind",
		link: "https://www.jie-tan.net/",
		image: "https://www.jie-tan.net/img/MyPhoto.jpg",
		time: "9:30 - 10:00",
		title: "What research should we do in the fast changing world of robotics?",
		abstract: "AI robotics is moving faster than ever. For researchers and students navigating these rapid paradigm shifts, a natural question arises: what should we work on? In this talk, I will review the history of model-based robot learning, from hand-crafted models, to general-purpose physics simulators, to sample-efficient model-based RL, to video-based world models, and to frontier multimodal LLM agents. Across every transition, two trends stand out: scalability continually rises while the barrier to contribute collapses. Based on these observations, I will discuss future trends of robotics research and thoughts about how to choose research problems in the rapidly-changing AI robotics field.",
		bio: "Jie Tan is a Director in the robotics team of Google DeepMind. His research focuses on building robot foundation models and applying deep reinforcement learning on robots, with interests spanning locomotion, navigation, manipulation, simulation, and sim-to-real transfer. His team has pioneered recent paradigm shifts in robot learning, including deep reinforcement learning for locomotion and robot foundation models (e.g. SayCan, RT-1, RT-2, RT-X, Gemini Robotics). Jie Tan is also an adjunct professor at the Computer Science department at Stanford University. He got his PhD at the Computer Graphics Laboratory in Georgia Tech."
		},
		{
		id: "max-jiang",
		name: "Max Jiang",
		affiliation: "Waymo",
		link: "https://maxjiang.ml/",
		image: "https://maxjiang.ml/assets/img/max_profile_pic_sq.JPG",
		time: "11:00 - 11:30",
		title: "Closing the policy-simulation-evaluation autonomy loop with multimodal world action models",
		abstract: "Looped environments have presented themselves as an extremely promising avenue for recursive self-improvement across a range of vertical tasks, from frontier model development across coding and math/science domains to the autonomy stack. The core of the autonomy loop for physical intelligence involves three components, including the action policy, simulation and evaluation. In this talk, I will share recent advancements in the next generation Waymo World Model that unifies all components of the autonomy loop in a multimodal world action model and discuss the vast opportunities enabled by this new world modeling paradigm.",
		bio: "Max is currently a Senior Manager / Senior Staff Research Scientist at Waymo, where he leads the World Modeling research team in Waymo AI Foundations, building bleeding-edge world models for autonomy. His research interest is in building foundational generative models that serve the entire self driving stack, from end-to-end driving systems to end-to-end simulators."
		},
		{
		id: "hang-zhao",
		name: "Hang Zhao",
		affiliation: "Tsinghua University / Galaxea AI",
		link: "https://hangzhaomit.github.io/",
		image: "https://hangzhaomit.github.io/images/profile3.jpg",
		time: "11:30 - 12:00",
		title: "Making Robot Foundation Models Fast",
		abstract:
			"Frontier models now top robot manipulation benchmarks without " +
			"robot-specific training. Their physical understanding is " +
			"arriving fast. But these benchmarks pause the world while " +
			"the model thinks, and a real robot cannot wait. In this talk, " +
			"I ask what a robot should compute at execution time, and what " +
			"it should have learned beforehand. I will first show, with a " +
			"controlled experiment, how different ways of using a frontier " +
			"model fare once the clock keeps running: policies that ask " +
			"the model at every step collapse, while those that ask a few " +
			"times and let a faster layer act survive. I will then present " +
			"three ways to make that faster layer quick without making it " +
			"less capable: world action models that learn from video in " +
			"training and skip video generation at execution; " +
			"vision-language-action models that reason only when needed; " +
			"and streaming action tokenizers that execute as they are " +
			"generated. I will close with a request for evaluation: report " +
			"success before a deadline, with inference time counted.",
		bio:
			"Hang Zhao is an Assistant Professor at IIIS, Tsinghua " +
			"University, and a co-founder of Galaxea AI, a robotics " +
			"startup. His research spans foundation models for robot " +
			"manipulation, agile whole-body locomotion, and " +
			"vision-centric autonomous driving. Before joining Tsinghua, " +
			"he was a research scientist at Waymo. He received his Ph.D. " +
			"from MIT, advised by Professor Antonio Torralba."
		},
		{
		id: "paul-liang",
		name: "Paul Liang",
		affiliation: "MIT",
		link: "https://pliang279.github.io/",
		image: "https://pliang279.github.io/images/paul-liang-headshot-small.jpg",
		time: "14:00 - 14:30",
		title: "Explorations in Tactile and Olfactory Sensing",
		abstract:
			"In this talk, I will explore emerging directions in tactile " +
			"and olfactory sensing, from robotic perception and " +
			"interaction through touch to smell sensing and transmission. " +
			"Adding these new sensory modalities to the AI toolkit " +
			"introduces new capabilities in robotics, multimodal AI, and " +
			"human-centered AI.",
		bio:
			"Paul Liang is an Assistant Professor at MIT where he directs " +
			"the Multisensory Intelligence Group. His research develops " +
			"the foundations of multisensory and compounding intelligence " +
			"to advance human capabilities and well-being. He has received " +
			"multiple best paper awards, the CMU Distinguished " +
			"Dissertation Award, research awards from Microsoft, Nvidia, " +
			"and Meta, and the Alan J. Perlis Teaching Award."
		},
		{
		id: "tsung-yi-lin",
		name: "Tsung-Yi Lin",
		affiliation: "NVIDIA Research",
		link: "https://tsungyilin.info/",
		image: "https://tsungyilin.info/images/tsungyi.jpeg",
		time: "14:30 - 15:00",
		title: "Physical AI Learns across Language, Vision, and Action",
		abstract:
			"Physical AI requires models that connect perception and " +
			"reasoning with the ability to act in the world. This talk " +
			"introduces NVIDIA Cosmos and explores how world foundation " +
			"models learn across language, vision, and action to support " +
			"generalizable robot intelligence. It examines how " +
			"understanding, generation, and policy learning can reinforce " +
			"one another, and how large-scale human video can complement " +
			"limited robot demonstrations. The talk also discusses neural " +
			"simulation for evaluating and refining policies before " +
			"real-world deployment. Together, these capabilities offer a " +
			"path toward physical AI systems that can interpret their " +
			"surroundings, anticipate the consequences of actions, and " +
			"perform tasks across diverse environments.",
		bio:
			"Tsung-Yi Lin is a Research Director at NVIDIA Cosmos Lab, " +
			"where he develops foundation models for physical AI. He led " +
			"the creation of the COCO dataset and developed influential " +
			"methods for object detection, including Feature Pyramid " +
			"Networks and Focal Loss. His work on Focal Loss for Dense " +
			"Object Detection received the Best Student Paper Award at " +
			"ICCV 2017. Together with his COCO collaborators, he received " +
			"the PAMI Mark Everingham Prize at ICCV 2023 and the " +
			"Koenderink Prize at ECCV 2024, recognizing COCO's lasting " +
			"impact on computer vision."
		}
	];
</script>

<svelte:head>
	<title>Robot Learning with World Models Workshop at NeurIPS 2026</title>
</svelte:head>

<div class="text-lg">
	<div class="flex w-full items-end justify-center font-serif">
		<div class="mx-8 w-full max-w-2xl pt-8 pb-8 text-black md:pt-28">
			<div class="mb-4 text-sm">
				<div class="inline-block rounded-md border border-black px-2 py-1 font-mono">
					NeurIPS WORKSHOP
				</div>
			</div>
			<div class="inline-block text-4xl">Robot Learning with World Models: Capabilities, Frontiers, and Challenges</div>
			<div class="text-md mt-8 text-gray-800">December 11th, 2026</div>
			<div class="text-sm text-gray-500">Sydney, Australia</div>
		</div>
	</div>
	<!-- <div class="w-full border-b border-gray-500"></div> -->
	<div
		class="sticky top-0 z-10 my-2 flex w-full items-start justify-center bg-gray-100/70 backdrop-blur-md md:py-1.5"
	>
		<div class="mx-8 w-full max-w-2xl select-none">
			<div
				class="my-2 flex flex-row flex-wrap items-center justify-start font-mono text-sm md:text-base"
			>
				<NavLink href="#schedule">SCHEDULE</NavLink>
				<div class="mx-2 text-gray-400">/</div>
				<NavLink href="#speakers">SPEAKERS</NavLink>
				<div class="mx-2 text-gray-400">/</div>
				<NavLink href="#talks">TALKS</NavLink>
				<div class="mx-2 text-gray-400">/</div>
				<NavLink href="#organizers">ORGANIZERS</NavLink>
				<div class="mx-2 text-gray-400">/</div>
				<NavLink href="#call">CALL FOR PAPERS</NavLink>
				<div class="mx-2 text-gray-400">/</div>
				<!-- <NavLink href="#papers">ACCEPTED PAPERS</NavLink> -->
			</div>
		</div>
	</div>
	<!-- <div class="flex w-full items-end justify-center font-serif">
		<div class="mx-8 w-full max-w-2xl text-black">
			<div class="mt-8 mb-8 flex text-sm md:text-base"></div>
		</div>
	</div> -->
	<Block padding="py-8" class="md:text-justify">
		<Intro />
		<p class="mt-4 font-bold text-red-600">
			The workshop will feature an exciting lineup of invited talks from
			leading researchers across academia and frontier labs, as well as an
			on-site demo by the NVIDIA Cosmos team, etc (15:15 - 16:15). We warmly invite you to join us!
    	</p>
	</Block>
	<Block>
		<h1 class="mb-6 text-2xl font-bold" id="schedule">Schedule</h1>
		<div class="mb-6 text-sm">
			<p><strong>Location:</strong> ICC Sydney Convention Centre Level 2 PARKSIDE 2</p>
		</div>
		<div>
			<table class="w-full border-collapse border border-gray-300 text-sm">
				<thead>
					<tr class="bg-gray-100">
						<th class="border border-gray-300 px-4 py-2 text-left whitespace-nowrap">Time</th>
						<th class="w-full border border-gray-300 px-4 py-2 text-left">Event</th>
					</tr>
				</thead>
				<tbody>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">8:00 - 8:10</td>
						<td class="w-full border border-gray-300 px-4 py-2">Opening Remarks</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">8:10 - 8:20</td>
						<td class="w-full border border-gray-300 px-4 py-2">Adaptive Rollout Truncation Based on Epistemic Uncertainty for Efficient Offline World Model Training (Oral)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">8:20 - 8:30</td>
						<td class="w-full border border-gray-300 px-4 py-2">ThinkWorld: World Imagination Reinforces Embodied Action Reasoning (Oral)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">8:30 - 9:00</td>
						<td class="w-full border border-gray-300 px-4 py-2">Invited Talk: "World Models Beyond the Visible" (Kristen Grauman)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">9:00 - 9:30</td>
						<td class="w-full border border-gray-300 px-4 py-2">Coffee Break</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">9:30 - 10:00</td>
						<td class="w-full border border-gray-300 px-4 py-2">Invited Talk: "What research should we do in the fast changing world of robotics?" (Jie Tan)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">10:00 - 10:10</td>
						<td class="w-full border border-gray-300 px-4 py-2">LIBERO-MAX: Do Robot Policies Adapt When the World Changes? (Oral)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">10:10 - 10:20</td>
						<td class="w-full border border-gray-300 px-4 py-2">PointZero: 3D Point Track Completion as a Spatiotemporal Pre-Training Objective (Oral)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">10:20 - 10:30</td>
						<td class="w-full border border-gray-300 px-4 py-2">Hydra-0: Action Flow for Generalist World Modeling and Control (Oral)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">10:30 - 10:40</td>
						<td class="w-full border border-gray-300 px-4 py-2">Multisensory Continual Learning: Adapting Pretrained Visuomotor Policies to Force (Oral)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">10:40 - 11:00</td>
						<td class="w-full border border-gray-300 px-4 py-2">Best Paper Award Ceremony</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">11:00 - 11:30</td>
						<td class="w-full border border-gray-300 px-4 py-2">Invited Talk: Closing the Policy-Simulation-Evaluation autonomy Loop with Multimodal World Action Models (Max Jiang)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">11:30 - 12:00</td>
						<td class="w-full border border-gray-300 px-4 py-2">Invited Talk: "Making Robot Foundation Models Fast" (Hang Zhao)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">12:00 - 13:00</td>
						<td class="w-full border border-gray-300 px-4 py-2">Lunch</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">13:00 - 14:00</td>
						<td class="w-full border border-gray-300 px-4 py-2">Poster Session</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">14:00 - 14:30</td>
						<td class="w-full border border-gray-300 px-4 py-2">Invited Talk: "Explorations in Tactile and Olfactory Sensing" (Paul Liang)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">14:30 - 15:00</td>
						<td class="w-full border border-gray-300 px-4 py-2">Invited Talk: "Physical AI Learns across Language, Vision, and Action" (Tsung-Yi Lin)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">15:00 - 15:15</td>
						<td class="w-full border border-gray-300 px-4 py-2">Coffee Break and Demo Setup</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">15:15 - 16:15</td>
						<td class="w-full border border-gray-300 px-4 py-2">Demo & Networking</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">16:15 - 17:00</td>
						<td class="w-full border border-gray-300 px-4 py-2">Panel Discussion (Tsung-Yi Lin, Paul Liang, Max Jiang, Jie Tan, Elahe Arani)</td>
					</tr>
					</tbody>
			</table>
		</div>
		<div class="mt-4 text-sm text-gray-600 italic">
			<p>All times are in Australian Eastern Standard Time (AEST).</p>
		</div>
	</Block>
	<Block padding="pb-4">
		<h1 class="mb-4 text-2xl font-bold" id="speakers">Invited Speakers</h1>
	</Block>
	<Block>
		<div class="flex flex-col items-center justify-center">
			<div class="flex flex-wrap justify-center">
				<Person
					name="Kristen Grauman"
					affiliation="UT Austin"
					link="https://www.cs.utexas.edu/~grauman/"
					image="https://www.cs.utexas.edu/~grauman/kristen.jpg"
				></Person>
				<Person
					name="Jie Tan"
					affiliation="Google DeepMind"
					link="https://www.jie-tan.net/"
					image="https://www.jie-tan.net/img/MyPhoto.jpg"
				></Person>
				<!--
				<Person
					name="Roberto Calandra"
					affiliation="TU Dresden"
					link="https://lasr.org/people/roberto-calandra"
					image="https://lasr.org/api/images/file/roberto_calandra.png"
				></Person>
				-->
				<Person
					name="Tsung-Yi Lin"
					affiliation="NVIDIA Research"
					link="https://tsungyilin.info/"
					image="https://tsungyilin.info/images/tsungyi.jpeg"
				></Person>
				<Person
					name="Hang Zhao"
					affiliation="Tsinghua University / Galaxea AI"
					link="https://hangzhaomit.github.io/"
					image="https://hangzhaomit.github.io/images/profile3.jpg"
				></Person>
				<!--
				<Person
					name="Wei-Chiu Ma"
					affiliation="Cornell University"
					link="https://www.cs.cornell.edu/~weichiu/"
					image="https://www.cs.cornell.edu/~weichiu/img/weichiu-mit-min.PNG"
				></Person>
				-->
				<!--
				<Person
					name="Franziska Meier"
					affiliation="Waymo"
					link="https://fmeier.github.io/"
					image="https://fmeier.github.io/images/me-large.png"
				></Person>
				-->
				<Person
					name="Paul Liang"
					affiliation="MIT"
					link="https://pliang279.github.io/"
					image="https://pliang279.github.io/images/paul-liang-headshot-small.jpg"
				></Person>
				<Person
					name="Max Jiang"
					affiliation="Waymo"
					link="https://maxjiang.ml/"
					image="https://maxjiang.ml/assets/img/max_profile_pic_sq.JPG"
				></Person>
			</div>
		</div>
	</Block>
	<Block>
		<h1 class="mb-6 scroll-mt-20 text-2xl font-bold" id="talks">
		Invited Talks
		</h1>
		<div class="space-y-6">
		{#each invitedTalks as talk (talk.id)}
			<article
			id="talk-{talk.id}"
			class="scroll-mt-20 rounded-lg border border-gray-200 bg-white p-5"
			>
			<div
				class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between"
			>
				<div class="flex items-center gap-3">
				<img
					src={talk.image}
					alt={talk.name}
					class="h-12 w-12 shrink-0 rounded-full object-cover"
				/>
				<div>
					<a
					href={talk.link}
					target="_blank"
					rel="noreferrer"
					class="text-base font-bold text-gray-900 hover:underline"
					>
					{talk.name}
					</a>
					<div class="text-sm text-gray-600">{talk.affiliation}</div>
				</div>
				</div>
				{#if talk.time}
				<span
					class="self-start rounded-md border border-gray-300 bg-gray-50 px-2 py-0.5 font-mono text-xs text-gray-700 sm:self-center"
				>
					{talk.time}
				</span>
				{/if}
			</div>
			{#if talk.title}
				<h2 class="mt-4 font-serif text-xl font-semibold text-gray-900">
				{talk.title}
				</h2>
			{:else}
				<h2 class="mt-4 font-serif text-xl italic text-gray-400">
				Title: TBD
				</h2>
			{/if}
			{#if talk.abstract}
				<details open class="mt-3">
				<summary
					class="cursor-pointer select-none font-mono text-xs font-semibold tracking-wider text-gray-500 uppercase hover:text-gray-800"
				>
					Abstract
				</summary>
				<p
					class="mt-2 whitespace-pre-line text-sm leading-relaxed text-gray-700 md:text-justify"
				>
					{talk.abstract}
				</p>
				</details>
			{/if}
			{#if talk.bio}
				<details class="mt-3 border-t border-gray-100 pt-3">
				<summary
					class="cursor-pointer select-none font-mono text-xs font-semibold tracking-wider text-gray-500 uppercase hover:text-gray-800"
				>
					Speaker Bio
				</summary>
				<p
					class="mt-2 whitespace-pre-line text-sm leading-relaxed text-gray-600 md:text-justify"
				>
					{talk.bio}
				</p>
				</details>
			{/if}
			{#if !talk.abstract && !talk.bio}
				<p class="mt-2 text-sm italic text-gray-500">
				Abstract and bio: TBD
				</p>
			{/if}
			</article>
		{/each}
		</div>
	</Block>
	<Block padding="pb-4">
		<h1 class="mb-4 text-2xl font-bold" id="organizers">Organizers</h1>
	</Block>
	<Block>
		<div class="flex flex-col items-center justify-center">
			<div class="flex flex-wrap justify-center">
				<Person
					name="Homanga Bharadhwaj"
					affiliation="Johns Hopkins University"
					link="https://homangab.github.io/"
					image="https://scholar.googleusercontent.com/citations?view_op=medium_photo&user=wwW4HRQAAAAJ&citpid=5"
				></Person>
				<Person
					name="Jing-Wen Chen"
					affiliation="National Taiwan University"
					link="https://joycelyn-chen.github.io/"
					image="https://joycelyn-chen.github.io/media/profile.jpg"
				></Person>
				<Person
					name="Hiroki Furuta"
					affiliation="Google DeepMind / University of Tokyo"
					link="https://frt03.github.io/"
					image="https://frt03.github.io/images/profile_2022.jpeg"
				></Person>
				<Person
					name="Kuang-Huei Lee"
					affiliation="Google DeepMind"
					link="https://kuanghuei.github.io/"
					image="./imgs/kuang.png"
				></Person>
				<Person
					name="Ruoshi Liu"
					affiliation="University of Maryland / Amazon FAR"
					link="https://ruoshiliu.github.io/"
					image="https://ruoshiliu.github.io/resources/ruoshi-1-small.jpg"
				></Person>
				<Person
					name="Zeyi Liu"
					affiliation="Stanford University"
					link="https://lzylucy.github.io/"
					image="https://lzylucy.github.io/assets/images/profile.jpg"
				></Person>
				<Person
					name="Yifu Qiu"
					affiliation="University of Edinburgh / University of Cambridge"
					link="https://yfqiu.netlify.app/"
					image="https://scholar.googleusercontent.com/citations?view_op=medium_photo&user=OA6GaMwAAAAJ&citpid=1"
				></Person>
				<Person
					name="Wenhao Yu"
					affiliation="Google DeepMind"
					link="https://wenhaoyu.weebly.com/"
					image="https://wenhaoyu.weebly.com/uploads/1/4/2/4/14248981/published/img-1723.jpg?1687933779"
				></Person>
			</div>
		</div>
	</Block>
	<Block>
		<h1 class="mb-4 text-2xl font-bold" id="call">Call For Papers</h1>
		<div class="text-base">
			<Call />
		</div>
	</Block>
	<!-- <Block>
		<h1 class="mb-4 text-2xl font-bold" id="papers">Accepted Papers</h1>
		<PaperList />
	</Block> -->

	<div class="mt-8 flex w-full justify-center bg-gray-100 pt-4 font-sans">
		<div class="mx-8 w-full max-w-3xl">
			<div class="flex w-full flex-col items-center justify-start">
				<div class="mt-4 mb-8 text-2xl text-gray-500">
					<a
						href="https://github.com/robowm-ws/robowm-ws.github.io"
						target="_blank"
						rel="noreferrer"
						class="mr-2"
					>
						<GithubIcon class="inline-block hover:text-black" />
					</a>
				</div>
			</div>
			<div class="mb-24 text-sm text-gray-600">
				This website is licensed under a <a
					class="underline"
					href="http://creativecommons.org/licenses/by-sa/4.0/"
					target="_blank"
					rel="noreferrer">Creative Commons Attribution-ShareAlike 4.0 International License</a
				>
				and is based on the
				<a class="underline" href="https://leela-interp.github.io/" target="_blank" rel="noreferrer"
					>Leela Interp</a
				> project. That means you're free to borrow the source code of this website with attribution.
			</div>
		</div>
	</div>
</div>
