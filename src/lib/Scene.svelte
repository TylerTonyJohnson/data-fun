<script>
	import { T, useTask } from '@threlte/core';
	import { interactivity, OrbitControls, Environment } from '@threlte/extras';
	import { Spring } from 'svelte/motion';
	import { AmbientLight } from 'three';

	let { color = 'orange' } = $props();

	const studioUrl = '/studio.hdr';

	interactivity();
</script>

<Environment url={studioUrl} />

<T.PerspectiveCamera
	makeDefault
	position={[4, 4, 4]}
	oncreate={(ref) => {
		ref.lookAt(0, 1, 0);
	}}
>
	<OrbitControls enableDamping />
</T.PerspectiveCamera>

<!-- <T.DirectionalLight position={[0, 10, 10]} castShadow /> -->
<!-- <T.AmbientLight intensity={0.5} /> -->

<T.Mesh rotation.y={0} position.y={0} castShadow>
	<T.BoxGeometry args={[1, 2, 1]} />
	<T.MeshStandardMaterial {color} roughness={0.25} />
</T.Mesh>

<!-- <T.Mesh rotation.x={-Math.PI / 2} receiveShadow>
	<T.CircleGeometry args={[2, 40]} />
	<T.MeshStandardMaterial color="white" />
</T.Mesh> -->
