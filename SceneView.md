		public static OnSceneFunc onSceneGUIDelegate;
		[SerializeField]
		public bool m_SceneLighting;
		public double lastFramingTime;
		public bool m_AudioPlay;
		public DrawCameraMode m_RenderMode;
		public bool m_ValidateTrueMetals;

		public SceneView();

		public static SceneView lastActiveSceneView { get; }
		public static ArrayList sceneViews { get; }
		public static SceneView currentDrawingSceneView { get; }
		public bool in2DMode { get; set; }
		public Quaternion rotation { get; set; }
		public Vector3 pivot { get; set; }
		public Camera camera { get; }
		public bool orthographic { get; set; }
		public float cameraDistance { get; }
		public Quaternion lastSceneViewRotation { get; set; }
		public SceneViewState sceneViewState { get; }
		public DrawCameraMode renderMode { get; set; }
		public bool isRotationLocked { get; set; }
		public float size { get; set; }

		[RequiredByNativeCodeAttribute]
		public static bool FrameLastActiveSceneView();
		[RequiredByNativeCodeAttribute]
		public static bool FrameLastActiveSceneViewWithLock();
		public static Camera[] GetAllSceneCameras();
		public static void RepaintAll();
		public static void ShowCompileErrorNotification();
		public virtual void AddItemsToMenu(GenericMenu menu);
		public void AlignViewToObject(Transform t);
		public void AlignWithView();
		public void FixNegativeSize();
		public bool Frame(Bounds bounds, bool instant = true);
		public bool FrameSelected(bool lockView);
		public bool FrameSelected();
		public void LookAt(Vector3 pos, Quaternion rot, float newSize, bool ortho);
		public void LookAt(Vector3 pos, Quaternion rot, float newSize, bool ortho, bool instant);
		public void LookAt(Vector3 pos, Quaternion rot, float newSize);
		public void LookAt(Vector3 pos, Quaternion rot);
		public void LookAt(Vector3 pos);
		public void LookAtDirect(Vector3 pos, Quaternion rot, float newSize);
		public void LookAtDirect(Vector3 pos, Quaternion rot);
		public void MoveToView();
		public void MoveToView(Transform target);
		public void OnDestroy();
		public override void OnDisable();
		public override void OnEnable();
		public void OnSelectionChange();
		public void SetSceneViewFiltering(bool enable);
		public void SetSceneViewShaderReplace(Shader shader, string replaceString);

		public class SceneViewState
		{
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
		}

		public delegate void OnSceneFunc(SceneView sceneView);
