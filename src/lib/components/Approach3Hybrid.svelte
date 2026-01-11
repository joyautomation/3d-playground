<script lang="ts">
	import { onMount } from 'svelte';
	import * as THREE from 'three';
	import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';
	import * as opentype from 'opentype.js';

	let container: HTMLDivElement;
	let text = $state('JOYJA');
	let useBlenderModels = $state(false);
	let updateTextCallback: ((newText: string) => void) | null = null;

	// Watch for text changes at component level
	$effect(() => {
		if (updateTextCallback) {
			updateTextCallback(text);
		}
	});

	onMount(() => {
		// Scene setup
		const scene = new THREE.Scene();
		scene.background = new THREE.Color(0x222222);

		// Camera
		const camera = new THREE.PerspectiveCamera(
			75,
			container.clientWidth / container.clientHeight,
			0.1,
			1000
		);
		camera.position.set(0, 0, 5);

		// Renderer
		const renderer = new THREE.WebGLRenderer({ antialias: true });
		renderer.setSize(container.clientWidth, container.clientHeight);
		container.appendChild(renderer.domElement);

		// Controls
		const controls = new OrbitControls(camera, renderer.domElement);
		controls.enableDamping = true;

		// Lighting
		const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
		scene.add(ambientLight);

		const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8);
		directionalLight.position.set(5, 5, 5);
		scene.add(directionalLight);

		let textGroup: THREE.Group | null = null;
		let nameplateMesh: THREE.Mesh | null = null;

		// Letter templates library (simulating pre-made Blender models)
		// In production, these would be loaded from GLB/GLTF files
		const letterTemplates = new Map<string, THREE.BufferGeometry>();

		function createLetterTemplate(letter: string): THREE.BufferGeometry {
			// This simulates a "high-quality Blender model" with controlled topology
			// In reality, you'd load these from GLB files created in Blender
			const shape = new THREE.Shape();

			// Simple letter shapes for demo (you'd load actual models)
			switch (letter.toUpperCase()) {
				case 'J':
					shape.moveTo(0.5, 0.8);
					shape.lineTo(0.5, 0.2);
					shape.quadraticCurveTo(0.5, -0.2, 0.2, -0.2);
					shape.quadraticCurveTo(-0.1, -0.2, -0.1, 0.1);
					shape.lineTo(0, 0.1);
					shape.quadraticCurveTo(0, 0, 0.2, 0);
					shape.quadraticCurveTo(0.35, 0, 0.35, 0.2);
					shape.lineTo(0.35, 0.8);
					shape.lineTo(0.5, 0.8);
					break;
				case 'O':
					shape.absellipse(0.25, 0.3, 0.3, 0.4, 0, Math.PI * 2, false, 0);
					const holePath = new THREE.Path();
					holePath.absellipse(0.25, 0.3, 0.18, 0.28, 0, Math.PI * 2, true, 0);
					shape.holes.push(holePath);
					break;
				case 'Y':
					shape.moveTo(0.25, 0.3);
					shape.lineTo(0, 0.8);
					shape.lineTo(0.15, 0.8);
					shape.lineTo(0.3, 0.48);
					shape.lineTo(0.45, 0.8);
					shape.lineTo(0.6, 0.8);
					shape.lineTo(0.35, 0.3);
					shape.lineTo(0.35, -0.2);
					shape.lineTo(0.25, -0.2);
					shape.lineTo(0.25, 0.3);
					break;
				case 'A':
					shape.moveTo(0.3, -0.2);
					shape.lineTo(0.05, 0.8);
					shape.lineTo(0.2, 0.8);
					shape.lineTo(0.25, 0.5);
					shape.lineTo(0.55, 0.5);
					shape.lineTo(0.6, 0.8);
					shape.lineTo(0.75, 0.8);
					shape.lineTo(0.5, -0.2);
					shape.lineTo(0.3, -0.2);
					shape.moveTo(0.3, 0.35);
					shape.lineTo(0.5, 0.35);
					shape.lineTo(0.4, 0.65);
					shape.lineTo(0.3, 0.35);
					break;
				default:
					// Fallback rectangle
					shape.moveTo(0, 0);
					shape.lineTo(0, 0.8);
					shape.lineTo(0.5, 0.8);
					shape.lineTo(0.5, 0);
					shape.lineTo(0, 0);
					break;
			}

			// Extrude with controlled topology
			const extrudeSettings = {
				depth: 0.2,
				bevelEnabled: true,
				bevelThickness: 0.03,
				bevelSize: 0.02,
				bevelSegments: 5,
				curveSegments: 24 // High quality curves
			};

			return new THREE.ExtrudeGeometry(shape, extrudeSettings);
		}

		// Load font for kerning data
		opentype.load('https://cdn.jsdelivr.net/npm/opentype.js@1.3.4/fonts/Roboto-Black.ttf', (err, font) => {
			if (err || !font) {
				console.error('Failed to load font:', err);
				return;
			}

			function updateText(newText: string) {
					// Remove old meshes
					if (textGroup) scene.remove(textGroup);
					if (nameplateMesh) scene.remove(nameplateMesh);

					textGroup = new THREE.Group();

					// Calculate positions using font metrics for accurate kerning
					const scale = 1 / font.unitsPerEm;
					let xOffset = 0;
					const letterPositions: { letter: string; x: number; width: number }[] = [];

					for (let i = 0; i < newText.length; i++) {
						const char = newText[i];
						const glyph = font.charToGlyph(char);
						const glyphWidth = glyph.advanceWidth || 0;

						// Get kerning with next character
						let kerning = 0;
						if (i < newText.length - 1) {
							const nextGlyph = font.charToGlyph(newText[i + 1]);
							kerning = font.getKerningValue(glyph, nextGlyph);
						}

						letterPositions.push({
							letter: char,
							x: xOffset * scale,
							width: glyphWidth * scale
						});

						xOffset += glyphWidth + kerning;
					}

					// Center the text
					const totalWidth = xOffset * scale;
					const centerOffset = -totalWidth / 2;

					// Create letter meshes using templates
					letterPositions.forEach(({ letter, x }) => {
						// Get or create letter template
						if (!letterTemplates.has(letter.toUpperCase())) {
							letterTemplates.set(letter.toUpperCase(), createLetterTemplate(letter));
						}

						const geometry = letterTemplates.get(letter.toUpperCase())!.clone();

						// Position based on kerning data from font
						geometry.translate(x + centerOffset, -0.3, 0);

						const material = new THREE.MeshStandardMaterial({
							color: 0x44ff88,
							metalness: 0.4,
							roughness: 0.3
						});

						const mesh = new THREE.Mesh(geometry, material);
						textGroup.add(mesh);
					});

					scene.add(textGroup);

					// Create nameplate base with rounded edges
					const plateWidth = totalWidth + 0.6;
					const plateHeight = 1.2;
					const plateDepth = 0.15;
					const radius = 0.1;

					// Create rounded rectangle shape
					const plateShape = new THREE.Shape();
					const x = -plateWidth / 2;
					const y = -plateHeight / 2;
					const width = plateWidth;
					const height = plateHeight;

					plateShape.moveTo(x + radius, y);
					plateShape.lineTo(x + width - radius, y);
					plateShape.quadraticCurveTo(x + width, y, x + width, y + radius);
					plateShape.lineTo(x + width, y + height - radius);
					plateShape.quadraticCurveTo(x + width, y + height, x + width - radius, y + height);
					plateShape.lineTo(x + radius, y + height);
					plateShape.quadraticCurveTo(x, y + height, x, y + height - radius);
					plateShape.lineTo(x, y + radius);
					plateShape.quadraticCurveTo(x, y, x + radius, y);

					const plateExtrudeSettings = {
						depth: plateDepth,
						bevelEnabled: true,
						bevelThickness: 0.02,
						bevelSize: 0.02,
						bevelSegments: 3
					};

					const plateGeometry = new THREE.ExtrudeGeometry(plateShape, plateExtrudeSettings);
					const plateMaterial = new THREE.MeshStandardMaterial({
						color: 0x333333,
						metalness: 0.7,
						roughness: 0.2
					});

					nameplateMesh = new THREE.Mesh(plateGeometry, plateMaterial);
					nameplateMesh.position.set(0, 0, -plateDepth / 2 - 0.15);
					scene.add(nameplateMesh);
				}

			// Initial text
			updateText(text);

			// Set up callback for reactive updates
			updateTextCallback = updateText;
		});

		// Animation loop
		function animate() {
			requestAnimationFrame(animate);
			controls.update();
			renderer.render(scene, camera);
		}
		animate();

		// Handle resize
		function handleResize() {
			camera.aspect = container.clientWidth / container.clientHeight;
			camera.updateProjectionMatrix();
			renderer.setSize(container.clientWidth, container.clientHeight);
		}
		window.addEventListener('resize', handleResize);

		// Cleanup
		return () => {
			updateTextCallback = null;
			window.removeEventListener('resize', handleResize);
			renderer.dispose();
			controls.dispose();
		};
	});
</script>

<div class="wrapper">
	<div class="controls">
		<h3>Approach 3: Hybrid (Recommended)</h3>
		<p class="description">
			Combines pre-modeled letter geometries (simulating Blender models) with opentype.js for
			accurate kerning and positioning. Best of both worlds!
		</p>
		<div class="input-group">
			<label for="text3">Text:</label>
			<input id="text3" type="text" bind:value={text} maxlength="20" />
		</div>
		<div class="info">
			<strong>How it works:</strong>
			<ol>
				<li>Load high-quality letter models from Blender (GLB/GLTF)</li>
				<li>Parse font file to extract kerning data</li>
				<li>Position pre-made models using font metrics</li>
				<li>Generate nameplate base to fit</li>
			</ol>
		</div>
		<div class="workflow">
			<strong>Production Workflow:</strong>
			<ol>
				<li>Model each letter in Blender with perfect topology</li>
				<li>Export as GLB files (J.glb, O.glb, etc.)</li>
				<li>Load font file (.ttf/.otf) for kerning data</li>
				<li>
					Use <code>font.getKerningValue()</code> to position models
				</li>
				<li>Generate nameplate base procedurally</li>
			</ol>
		</div>
		<div class="pros-cons">
			<div class="pros">
				<strong>Pros:</strong>
				<ul>
					<li>Perfect topology control (Blender)</li>
					<li>Accurate kerning (opentype.js)</li>
					<li>Reusable letter library</li>
					<li>Professional results</li>
					<li>Efficient rendering (instanced models)</li>
				</ul>
			</div>
			<div class="cons">
				<strong>Cons:</strong>
				<ul>
					<li>Upfront modeling work</li>
					<li>Need to model all characters</li>
					<li>Larger asset files</li>
				</ul>
			</div>
		</div>
	</div>
	<div class="viewport" bind:this={container}></div>
</div>

<style>
	.wrapper {
		display: flex;
		gap: 1rem;
		height: 600px;
		border: 1px solid #444;
		border-radius: 8px;
		overflow: hidden;
		background: #1a1a1a;
	}

	.controls {
		flex: 0 0 350px;
		padding: 1.5rem;
		background: #2a2a2a;
		overflow-y: auto;
	}

	.viewport {
		flex: 1;
		position: relative;
	}

	h3 {
		margin: 0 0 0.5rem 0;
		color: #44ff88;
		font-size: 1.2rem;
	}

	.description {
		margin: 0 0 1rem 0;
		color: #aaa;
		font-size: 0.9rem;
		line-height: 1.4;
	}

	.input-group {
		margin-bottom: 1rem;
	}

	label {
		display: block;
		margin-bottom: 0.5rem;
		color: #ddd;
		font-weight: 500;
	}

	input {
		width: 100%;
		padding: 0.5rem;
		background: #1a1a1a;
		border: 1px solid #444;
		border-radius: 4px;
		color: #fff;
		font-size: 1rem;
	}

	input:focus {
		outline: none;
		border-color: #44ff88;
	}

	.info,
	.workflow {
		margin: 1rem 0;
		padding: 1rem;
		background: #1a1a1a;
		border-radius: 4px;
		font-size: 0.85rem;
	}

	.info strong,
	.workflow strong {
		color: #fff;
		display: block;
		margin-bottom: 0.5rem;
	}

	.info ol,
	.workflow ol {
		margin: 0;
		padding-left: 1.5rem;
		color: #ccc;
	}

	.info li,
	.workflow li {
		margin-bottom: 0.4rem;
		line-height: 1.4;
	}

	code {
		background: #0a0a0a;
		padding: 0.2rem 0.4rem;
		border-radius: 3px;
		font-family: 'Courier New', monospace;
		font-size: 0.9em;
		color: #44ff88;
	}

	.pros-cons {
		margin-top: 1.5rem;
		font-size: 0.85rem;
	}

	.pros,
	.cons {
		margin-bottom: 1rem;
	}

	.pros strong {
		color: #44ff88;
	}

	.cons strong {
		color: #ff8844;
	}

	ul {
		margin: 0.5rem 0 0 0;
		padding-left: 1.5rem;
		color: #ccc;
	}

	li {
		margin-bottom: 0.25rem;
	}
</style>
