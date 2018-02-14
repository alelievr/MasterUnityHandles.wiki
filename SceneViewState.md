# SceneViewState

			public bool showFog;
			public bool showMaterialUpdate;
			public bool showSkybox;
			public bool showFlares;
			public bool showImageEffects;
			public bool showParticleSystems;

			public SceneViewState();
			public SceneViewState(SceneViewState other);

			public bool IsAllOn();
			public void Toggle(bool value);