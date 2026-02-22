<script>
	// I'm designing a shape thing

	import { Canvas } from '@threlte/core';
	import Scene from '$lib/Scene.svelte';

	let options = $state([
		{
			name: 'Color',
			values: [
				{
					id: 'maroon',
					label: 'Maroon',
					description: 'A nice clean color',
					price: 150
				},
				{
					id: 'rebeccapurple',
					label: 'Rebecca',
					description:
						'A rich and vibrant purple color that is often associated with creativity and luxury.',
					price: 80
				},
				{
					id: 'teal',
					label: 'Teal',
					description:
						'A calming and refreshing color that combines the soothing qualities of blue with the invigorating energy of green.',
					price: 60
				}
			],
			selected: {}
		}
	]);

	let totalPrice = $derived(
		options.reduce((total, option) => total + (option.selected?.price || 0), 0)
	);

	let relativePrices = $derived(
		options.map((option) =>
			option.values.map((value) => {
				const priceDiff = value.price - (option.selected?.price || 0);

				const priceString = priceDiff > 0 ? `+${priceDiff}` : priceDiff < 0 ? `${priceDiff}` : 'x';

				return priceString;
			})
		)
	);
</script>

<div class="frame">
	<div class="decisions">
		{#each options as option}
			<div class="decision">
				<!-- MATERIAL -->
				<p class="decision-name">
					<span>
						{option.name}
					</span>
					<span>
						{option.selected?.price || ''}
					</span>
				</p>
				<div class="button-container">
					{#each option.values as value}
						<!-- LEATHER -->
						<button
							onclick={() => (option.selected = value)}
							class:selected={option.selected?.id === value.id}
							class="stacked"
							style="background-color: {option.name === 'Color' ? value.id : ''}"
						>
							<span>
								{value.label}
							</span>
							<span>
								{relativePrices[options.indexOf(option)][option.values.indexOf(value)]}
							</span>
						</button>
					{/each}
				</div>
			</div>
		{/each}
	</div>
	<div class="decisions">
		{#each options as option}
			<div class="line">
				<p>{option.name}:</p>
				<p>{option.selected?.id}</p>
				<p>{option.selected?.price || 0}</p>
			</div>
		{/each}
		<div class="line">
			<p>Total Price:</p>
			<p>{totalPrice}</p>
		</div>
	</div>
	<div class="decisions">
		<Canvas>
			<Scene color={options.find((o) => o.name === 'Color')?.selected?.id} />
		</Canvas>
	</div>
</div>

<style>
	.frame {
		display: grid;
		width: 100vw;
		grid-template-columns: 1fr 1fr 1fr;

		outline: solid white 2px;
	}

	.decisions {
		display: flex;
		flex-direction: column;
		border: 1px solid #ccc;

		padding: 20px;
		gap: 20px;
		margin: 1rem;

		box-shadow: 5px 5px 10px white;
		font-family: Arial, sans-serif;

		/* animation: rotate 1s ease-in-out infinite alternate; */
	}

	.decision-name {
		display: flex;
		justify-content: space-between;

		font-weight: bold;
		margin-bottom: 10px;
	}

	.button-container {
		display: flex;
		gap: 10px;
	}

	.line {
		display: flex;
		gap: 1rem;
		justify-content: space-between;
	}

	.selected {
		/* background-color: #007bff; */
		/* color: white; */
		outline: white solid 4px;
	}

	.stacked {
		display: flex;
		flex-direction: column;
		align-items: center;
	}

	@keyframes rotate {
		from {
			transform: rotate(5deg);
		}

		to {
			transform: rotate(-5deg);
		}
	}
</style>
