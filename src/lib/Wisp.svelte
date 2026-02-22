<script lang="ts">
	import { T, useTask, useThrelte } from '@threlte/core';
	import {
		interactivity,
		OrbitControls,
		MeshLineGeometry,
		MeshLineMaterial,
		useTexture,
		Grid,
		Outlines
	} from '@threlte/extras';
	import { Vector3, CatmullRomCurve3 } from 'three';
	import { Spring } from 'svelte/motion';
	import { Box3, Box3Helper, Sphere, Mesh } from 'three';

	const gradient = useTexture('/gradient.png');

	let { scene, camera } = useThrelte();

	let boundingSphere = $state({ center: new Vector3(), radius: 1 });

	let wisp = $state({
		start: new Vector3(0, 0, 0),
		end: new Vector3(-5, 10, 0),
		height: 8,
		width: 4
	});

	/* 
        OPTION BALOONS
    */
	let optionCount = $state(5);
	let optionSize = $state(0.5);
	let options = $derived(
		Array.from({ length: optionCount }, (_, i) => {
			const angle = (i / optionCount) * Math.PI * 2;
			return {
				position: new Vector3(
					Math.cos(angle) * wisp.width,
					wisp.height,
					Math.sin(angle) * wisp.width
				)
			};
		})
	);

	let optionScales = $derived(
		Array.from({ length: optionCount }).map(() => new Spring(1.0, { stiffness: 0.1, damping: 0.3 }))
	);

	let selectedOption = $state();
	const selectedColor = 'limegreen';

	/* 
        Straight Line Stuff
    */

	function getPointOffset(start: Vector3, end: Vector3, offset: number) {
		const dir = new Vector3().subVectors(end, start).normalize();

		return dir.multiplyScalar(offset).add(start);
	}

	let linePoints = $derived(
		options.map((option) => [
			getPointOffset(wisp.start, option.position, 0.15),
			getPointOffset(option.position, wisp.start, optionSize)
		])
	);

	let lineGroup = $state<Group>();

	// Center Camera
	$effect(() => {
		if (!lineGroup) return;
		const box = new Box3().setFromObject(lineGroup);
		console.log(box);
		const sphere = box.getBoundingSphere(new Sphere());
		console.log(sphere);
		const fov = camera.current.fov * (Math.PI / 180);
		const distance = sphere.radius / Math.sin(fov / 2);

		boundingSphere = { center: sphere.center.clone(), radius: sphere.radius };

		camera.current.position.set(distance, sphere.center.y, distance);
		camera.current.lookAt(sphere.center);
	});

	interactivity();

	/* 
        Wisp Stuff
    */

	let time = $state(0);
	let wispPoints = $state(getWispPoints(0));

	function getWispPoints(t) {
		const controlPoints = Array.from({ length: 12 }, (_, i) => {
			const s = i / 11;
			const y = s * 10;
			const amplitude = s * s * 2.5;
			const angle = s * Math.PI * 3 + t; // t offsets the wave over time
			return new Vector3(Math.sin(angle) * amplitude, y, Math.cos(angle) * amplitude * 0.5);
		});

		const curve = new CatmullRomCurve3(controlPoints, false, 'catmullrom', 0.5);
		return curve.getPoints(100);
	}

	/* 
        Animation Stuff
    */

	let opacity = $state(0.8);
	let flickerTarget = $state(0.8);

	useTask((delta) => {
		// Occasionally jump to a new target
		if (Math.random() < 0.1) {
			flickerTarget = 0.1 + Math.random() * 0.5;
		}
		// opacity += (flickerTarget - opacity) * delta * 5;

		time -= delta * 1; // controls animation speed
		wispPoints = getWispPoints(time);
	});

	const branches = $state(5);

	// Faked Fog
	// useTask(() => {
	// 	const dist = camera.current.position.distanceTo(boundingSphere.center);
	// 	opacity = Math.max(0, 1 - dist / 10); // 20 = fog distance
	// });
</script>

<!-- ENVIRONMENT -->
<T.FogExp2 attach="fog" args={['#000', 0.005]} />
<T.Color attach="background" args={['#DDD']} />

<T.PerspectiveCamera makeDefault position={[0, 5, 15]}>
	<OrbitControls
		enableDamping
		target={[boundingSphere.center.x, boundingSphere.center.y, boundingSphere.center.z]}
	/>
</T.PerspectiveCamera>

<T.DirectionalLight position={[5, 5, 5]} intensity={1} />

<!-- SEED -->
<T.Mesh position={[wisp.start.x, wisp.start.y, wisp.start.z]}>
	<T.SphereGeometry args={[0.15, 32, 32]} />
	<T.MeshBasicMaterial color={'black'} />
</T.Mesh>

<!-- WISP -->
{#each Array(branches) as _, i}
	<T.Mesh rotation.y={(i * (2 * Math.PI)) / branches}>
		<MeshLineGeometry points={wispPoints} />
		{#await gradient then alphaMap}
			<MeshLineMaterial
				width={0.3}
				color={'black'}
				transparent
				{alphaMap}
				{opacity}
				depthTest={true}
				depthWrite={false}
			/>
		{/await}
	</T.Mesh>
{/each}

<!-- LINE -->
{#if selectedOption}
	<T.Mesh>
		<MeshLineGeometry points={[new Vector3(0, 0, 0), new Vector3(0, wisp.height, 0)]} />
		<MeshLineMaterial width={0.1} color={'black'} />
	</T.Mesh>
{:else}
	<T.Group bind:ref={lineGroup}>
		{#each linePoints as points}
			<T.Mesh>
				<MeshLineGeometry {points} />
				<MeshLineMaterial width={0.1} color={'black'} />
			</T.Mesh>
		{/each}
	</T.Group>
{/if}

<!-- SOCKETS -->
{#if selectedOption }
	<T.Mesh
		position={[0, wisp.height, 0]}
		scale={optionScales[selectedOption].current}
		onpointerenter={() => optionScales[selectedOption].set(1.25)}
		onpointerleave={() => optionScales[selectedOption].set(1.0)}
		onclick={() => (selectedOption = null)}
	>
		<T.SphereGeometry args={[optionSize, 32, 32]} />
		<T.MeshBasicMaterial color={'gray'} transparent opacity={0.5} />
		<Outlines
			color={selectedOption === selectedOption ? selectedColor : 'black'}
			transparent
			thickness={0.1}
		/>
	</T.Mesh>
{:else}
	{#each options as option, i}
		<T.Mesh
			position={[option.position.x, option.position.y, option.position.z]}
			scale={optionScales[i].current}
			onpointerenter={() => optionScales[i].set(1.25)}
			onpointerleave={() => optionScales[i].set(1.0)}
			onclick={() => {
				console.log(i);
				selectedOption = i;
			}}
		>
			<T.SphereGeometry args={[optionSize, 32, 32]} />
			<T.MeshBasicMaterial color={'gray'} transparent opacity={0.5} />
			<Outlines
				color={selectedOption === i ? selectedColor : 'black'}
				transparent
				thickness={0.1}
			/>
		</T.Mesh>
	{/each}
{/if}

<!-- SEED 2 -->
<!-- <T.Mesh position={[0, 10, 0]}>
	<T.SphereGeometry args={[0.15, 32, 32]} />
	<T.MeshBasicMaterial color={'black'} />
</T.Mesh> -->

<!-- 
    DEBUG
-->

<!-- GRID -->
<!-- <Grid
	args={[10, 10]}
	position={[0, 0, 0]}
	rotation={[0, Math.PI / 2, 0]}
	opacity={0.15}
	transparent
/> -->

<!-- BOUNDING SPHERE -->
<!-- <T.Mesh position={[boundingSphere.center.x, boundingSphere.center.y, boundingSphere.center.z]}>
	<T.SphereGeometry args={[boundingSphere.radius, 16, 16]} />
	<T.MeshBasicMaterial color="red" wireframe transparent opacity={0.2} />
</T.Mesh> -->

<!-- OPTION SPHERE -->
<!-- <T.Mesh position={[0, wisp.height, 0]}>
	<T.SphereGeometry args={[wisp.width, 16, 16]} />
	<T.MeshBasicMaterial color="teal" wireframe />
</T.Mesh> -->
