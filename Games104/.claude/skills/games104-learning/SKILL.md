---
name: games104-learning
description: Chapter-based Games104 learning workflow. Set up Assets/ChapterXX folders, implement engine concepts in Unity, and follow the rendering/shader track integrated with Games101 fundamentals.
platform: claude
---

# Games104 Learning Workflow

Use this skill when working through Games104 (Pilot Engine) chapters in this Unity project. Each chapter maps to a subfolder under `Assets/` containing scenes, scripts, shaders, and notes for that chapter's engine concepts.

## Chapter Setup

For each new chapter:

1. Create the chapter folder: `Assets/ChapterXX/`
2. Create a minimal scene: `Assets/ChapterXX/ChapterXX.unity`
3. Optional sub-structure:
   ```
   Assets/ChapterXX/
     Scripts/        - C# scripts
     Shaders/        - Shader files (rendering chapters)
     Materials/      - Materials (rendering chapters)
     Prefabs/        - Prefabs
     Scenes/         - Additional sub-scenes
   ```
4. Start simple — a single scene demonstrating the core concept is better than a complex setup

## Learning Loop

For each chapter topic:

1. **Understand the theory** — What problem does this engine subsystem solve? What are the key data structures and algorithms?
2. **Implement the core** — Build the minimal working version in Unity C# or ShaderLab. Prefer self-contained scripts that demonstrate one concept clearly.
3. **Inspect & verify** — Use Unity MCP (Play Mode, scene inspection, console logs) to confirm behavior matches theory.
4. **Iterate** — Add edge cases, compare alternatives, measure performance where relevant.

## Code Patterns for Engine Concepts

### Subsystem as a MonoBehaviour

```csharp
// Assets/Chapter04/SimplePhysics.cs
// Minimal rigid-body simulation: position += velocity * dt
using UnityEngine;

public class SimplePhysics : MonoBehaviour
{
    public Vector3 velocity;
    public Vector3 acceleration = new Vector3(0, -9.81f, 0);

    void Update()
    {
        velocity += acceleration * Time.deltaTime;
        transform.position += velocity * Time.deltaTime;
    }
}
```

### Editor visualization with Gizmos

```csharp
void OnDrawGizmos()
{
    Gizmos.color = Color.red;
    Gizmos.DrawRay(transform.position, velocity);
}
```

### Data-driven system with ScriptableObject

```csharp
[CreateAssetMenu(menuName = "Games104/AnimationClip")]
public class SimpleClip : ScriptableObject
{
    public Vector3[] keyPositions;
    public float duration;
    public AnimationCurve curve;
}
```

## Rendering & Shader Track

Rendering chapters (Chapter02 and beyond) are the deepest track. They integrate Games101 fundamentals into Unity ShaderLab/HLSL from the ground up.

### Progressive Shader Learning Path

| Stage | Topics | Shader Type |
|-------|--------|-------------|
| 1. Basic | Vertex/fragment shader, coordinate spaces, MVP transform | Unlit shader |
| 2. Lighting | Diffuse (Lambert), specular (Blinn-Phong), ambient | Surface shader / vertex-fragment |
| 3. Textures | UV mapping, normal maps, sampling, filtering | Surface shader |
| 4. Shadows | Shadow mapping, cascaded shadows, PCF | Vertex-fragment with shadow pass |
| 5. PBR | BRDF, metal/rough workflow, IBL, Fresnel | Surface shader (Standard) |
| 6. Advanced | Post-processing, compute shaders, ray marching | ImageEffect / Compute |

### Shader File Template

```hlsl
// Assets/Chapter02/Shaders/01_SimpleUnlit.shader
Shader "Games104/Chapter02/SimpleUnlit"
{
    Properties
    {
        _MainTex ("Texture", 2D) = "white" {}
        _Color ("Color", Color) = (1,1,1,1)
    }
    SubShader
    {
        Pass
        {
            CGPROGRAM
            #pragma vertex vert
            #pragma fragment frag
            #include "UnityCG.cginc"

            struct appdata
            {
                float4 vertex : POSITION;
                float2 uv : TEXCOORD0;
            };

            struct v2f
            {
                float2 uv : TEXCOORD0;
                float4 vertex : SV_POSITION;
            };

            sampler2D _MainTex;
            float4 _MainTex_ST;
            float4 _Color;

            v2f vert (appdata v)
            {
                v2f o;
                o.vertex = UnityObjectToClipPos(v.vertex);
                o.uv = TRANSFORM_TEX(v.uv, _MainTex);
                return o;
            }

            fixed4 frag (v2f i) : SV_Target
            {
                fixed4 col = tex2D(_MainTex, i.uv) * _Color;
                return col;
            }
            ENDCG
        }
    }
}
```

### Games101 ↔ Unity Shader Mapping

| Games101 Concept | Unity/ShaderLab Equivalent |
|-----------------|---------------------------|
| Model/View/Projection matrices | `UnityObjectToClipPos()`, `UNITY_MATRIX_MVP` |
| Homogeneous coordinates | `float4` positions with w-division |
| Barycentric coordinates | Interpolated `TEXCOORD` semantics |
| Blinn-Phong shading | Built-in `UnityCG.cginc` helpers: `UnityWorldSpaceLightDir()`, `UnityWorldSpaceViewDir()` |
| Shadow mapping | `SHADOW_CASTER_FRAGMENT`, `UnitySampleShadowmap()` |
| Texture filtering | `sampler2D` with `tex2D`, wrap/filter modes in Properties |

### Shader Workflow with Unity MCP

1. Write shader file in chapter folder
2. `request_recompile` via MCP to compile
3. Create a material using the shader (`Assets/ChapterXX/Materials/`)
4. Apply to a GameObject, verify in scene view or Play Mode
5. Iterate — adjust values, read back via MCP

## Unity MCP Integration

This skill works alongside `funplay-unity-mcp-workflow` for Unity interaction:

- **Editing scripts/shaders** → Write files directly, then `request_recompile` + `wait_for_compilation`
- **Inspecting scene** → Use MCP hierarchy tools or `execute_code`
- **Play Mode testing** → `enter_play_mode`, inspect via MCP, `exit_play_mode`
- **Verification** → Always read back actual values after changes

## Chapter Knowledge Checklist

After completing each chapter, verify:

- [ ] Core data structures and algorithms are implemented and working
- [ ] At least one runnable scene demonstrates the subsystem
- [ ] Key performance characteristics are understood (time/space complexity, memory layout)
- [ ] For rendering chapters: corresponding shader is written and verified in scene
- [ ] Edge cases and failure modes are considered
- [ ] Chapter notes are saved in the chapter folder
