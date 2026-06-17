# Migration Notes — residual scanner hits (reviewed)

The real call sites are in the **build logic compiled against the preview distribution**:
the settings/convention plugins under `repo/`, the root and subproject `*.gradle.kts`
scripts, and the `kotlin-native/build-tools` included build. Those were rewritten and
verified by the `` Verify with `./gradlew help` `` and `` Verify with `./gradlew assemble` ``
commits (e.g. `TestFilter.excludePatterns`/`includePatterns` → `SetProperty`,
`JavaForkOptions.jvmArgumentProviders` → `ListProperty` `.add()`/`.addAll()`,
`Test.classpath`/`testClassesDirs` → `ConfigurableFileCollection.setFrom()`,
`*ArtifactRepository.url` → `Property<URI>`, exec-spec `executable`/`args`/`standardOutput`
→ `.set()`, `BuildCache`/archive booleans → `Property<Boolean>`).

**Important: the Kotlin Gradle Plugin source is NOT migrated.** Every source set under
`libraries/tools/kotlin-gradle-plugin*/src/` (and the related KGP-family plugin modules)
compiles against a **pinned Gradle API version 7.6** — see
`repo/gradle-build-conventions/gradle-plugins-common/src/main/kotlin/gradle/GradlePluginVariant.kt`,
`GRADLE_MIN("main", "7.6", "7.6", …)` — chosen for backward compatibility, **not** against
the preview distribution. On Gradle 7.6 these accessors are still the old non-lazy API
(`setArgs`, `setClasspath`, `isPreserveFileTimestamps`, `url: URI`, …), so every scanner hit
in KGP source is a **false positive for this migration** and the source is intentionally left
on the 7.6 API (see section 9). (An earlier pass mistakenly rewrote a few KGP files to the
lazy API; that broke `:kotlin-gradle-plugin:compileCommonKotlin` against the 7.6 API and was
reverted.)

Everything below is a residual hit the scanner still reports but which is **not** a
removed/changed Gradle accessor at the call site. Each group names the actual
construct that produced the false positive (the scanner matches by method name and,
for Cat-B, by any matching import in the file — not by receiver type). The handful of
genuinely-lazy assignments that the scanner cannot see (Kotlin `prop = value`,
file-collection `=`/`-=`) are left for the `./gradlew help`/`assemble` compile passes,
as noted in the relevant entries.

## 1. `getFile()` — KGP's own `Provider<RegularFile|Directory>.getFile()` extension

`libraries/.../gradle/utils/fileUtils.kt:123-126` declares
`internal fun Provider<RegularFile>.getFile(): File = get().asFile` (and the `Directory`
overload). Every Cat-B `file` hit below is a call to that extension on a KGP `Provider`,
not `IvyArtifact.getFile()` / any migrated Gradle `getFile()`. The extension already
resolves the provider, so nothing changes.

- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/KotlinLLDBScript.kt — file@51,52
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/CheckXcodeTargetsConfigurationTask.kt — file@200,220,236,260
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XcodeVersionTask.kt — file@50,103
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/internal/SwiftExportAction.kt — file@60,78
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/BuildSPMSwiftExportPackage.kt — file@95,106,108,129,165
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/GenerateSPMPackageFromSwiftExport.kt — file@67,79,88,100,132,145
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/MergeStaticLibrariesTask.kt — file@42
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/SwiftExportTask.kt — file@81
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/ComputeLocalPackageDependencyInputFiles.kt — file@57
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/SwiftImportSetupAction.kt — file@809
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/xcodeIntegrations.kt — file@127,229
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/uklibs/publication/ArchiveUklibTask.kt — file@72,73,79,80
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/AbstractSetupTask.kt — file@122,123
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/nodejs/NodeJsExec.kt — file@89
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/Npm.kt — file@28,139
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/NpmProject.kt — file@129
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/PublicPackageJsonTask.kt — file@79
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/resolver/KotlinCompilationNpmResolution.kt — file@150
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/tasks/KotlinToolingSetupTask.kt — file@65,73
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/swc/SwcEnvSpec.kt — file@33
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/WebpackBundleKotlinJsTests.kt — file@101
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/typescript/TypeScriptValidationTask.kt — file@99
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpack.kt — file@290
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/yarn/YarnSetupTask.kt — file@37
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/yarn/YarnWorkspaces.kt — file@28,97
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/DefFileTask.kt — file@37,41
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/DummyFrameworkTask.kt — file@69,100,109,126,150
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/PodBuildTask.kt — file@92
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/PodSetupBuildTask.kt — file@57
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/PodspecTask.kt — file@130
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/tasks/FatFrameworkTask.kt — file@183
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/tasks/KotlinNativeTasks.kt — file@1004
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenEnvSpec.kt — file@36
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenExec.kt — file@128
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenWorkAction.kt — file@33,35,37
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/d8/D8EnvSpec.kt — file@57
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/internal/WasmBinaryTransform.kt — file@200
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/nodejs/WasmNodeJsRootPlugin.kt — file@129
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/nodejs/WasmNpmTooling.kt — file@47,49
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/web/nodejs/BaseNodeJsEnvSpec.kt — file@44
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/web/nodejs/NodeJsRootPluginApplier.kt — file@196
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/web/yarn/BaseYarnRootEnvSpec.kt — file@72
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/Kotlin2JsCompile.kt — file@211,351

## 2. `getName()` overrides of `org.gradle.api.Named` (read-only `String`)

Each file declares `override fun getName(): String` because the enclosing type
implements `org.gradle.api.Named` (or an enum / `ModuleVersionIdentifier`). `Named.name`
is a plain read-only `String` and is not migrated; the scanner pairs the name `getName`
with `IvyArtifact.name`/`MavenPublication.name` only because such a type is imported
elsewhere in the file. These are declarations/reads of a non-lazy `String`, unchanged.

- kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/bitcode/CompileToBitcodePlugin.kt — name@183,433
- kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/gradle/plugin/konan/tasks/KonanCompileTask.kt — name@52
- kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/konan/target/TargetWithSanitizer.kt — name@24
- kotlin-native/performance/buildSrc/src/main/kotlin/benchmark/SwiftBenchmarkingPlugin.kt — name@63
- libraries/reflect/build.gradle.kts — name@115 (`base.archivesName`/component `getName()` read, plain String)
- libraries/tools/kotlin-compose-compiler/src/common/kotlin/org/jetbrains/kotlin/compose/compiler/gradle/ComposeFeatureFlags.kt — name@27,38
- libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/KotlinCompilation.kt — name@318
- libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/KotlinPlatformType.kt — name@69
- libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/KotlinTarget.kt — name@163
- libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/NativeBinaryTypes.kt — name@45
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/dsl/KotlinNativeBinaryContainer.kt — name@54,149,152,164
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/KotlinSoftwareComponent.kt — name@46,191
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/KotlinTargetSoftwareComponentImpl.kt — name@172
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/internal/SwiftExportedDependency.kt — name@35,45
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/external/ExternalKotlinTargetComponent.kt — name@51
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/external/ExternalKotlinTargetSoftwareComponent.kt — name@59
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/sources/DefaultKotlinSourceSet.kt — name@71
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/KotlinJsCompilerAttribute.kt — name@19,23 (`enum ... : Named`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/KotlinWasmCompilerAttribute.kt — name@18,22 (`enum ... : Named`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/ir/KotlinJsBrowserTestImpl.kt — name@35
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/ir/KotlinJsIrSubTarget.kt — name@42
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpackRule.kt — name@66,148,154,156
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/NativeBinaries.kt — name@151

## 3. Read-only `getDisplayName()` / `getPath()` reads

`Describable.getDisplayName()` and `Task.getPath()` return plain `String` and are not
lazy-migrated; these are reads/overrides of those, flagged only because the file imports
a migrated type with a same-named property.

- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/testing/TCServiceMessagesClient.kt — displayName@450
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/internal/CustomPropertiesFileValueSource.kt — displayName@39 (`ValueSource.getDisplayName()` override)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/RequiresNpmDependenciesTask.kt — path@28 (`Task.getPath()` read)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/KotlinWasmD8.kt — path@80
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/jvm/tasks/KotlinJvmTest.kt — displayName@44

## 4. `setUrl(...)` — only `setUrl(java.net.URI)` was removed; `setUrl(Object)` is retained

`migration-data.json` removes only `UrlArtifactRepository.setUrl(java.net.URI)`. The
`MavenArtifactRepository.setUrl(Object)` / `mavenCentral { setUrl(String) }` convenience
overload still exists, so these `setUrl("…")` / `setUrl(uri)` calls bind to `setUrl(Object)`
and still compile. The name-only scanner cannot tell the overloads apart. (Real
`url`-property writes — where the value is consumed as `Property<URI>` — were rewritten in
`MavenRepositories.kt`.) The `help` pass will surface any that genuinely do not resolve.

- build.gradle.kts — url@282
- kotlin-native/build-tools/settings.gradle.kts — url@12
- kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/CopySamples.kt — url@62 (inside a String literal template, not a real call)
- kotlin-native/performance/buildSrc/settings.gradle.kts — url@7,15
- kotlin-native/performance/settings.gradle.kts — url@11,38
- repo/gradle-build-conventions/gradle-plugins-common/src/main/kotlin/plugins/KotlinBuildPublishingPlugin.kt — url@180 (`setUrl(repoUrl)` → `setUrl(Object)`)
- repo/gradle-build-conventions/settings.gradle.kts — url@10
- repo/gradle-build-conventions/swc-configuration/build.gradle.kts — url@11
- repo/gradle-build-conventions/test-federation-convention/codegen.gradle.kts — url@20
- repo/gradle-settings-conventions/settings.gradle.kts — url@12
- repo/kotlin-build-helpers/settings.gradle.kts — url@3
- repo/kotlin-build-helpers/src/repositories.kt — url@13,31,49,67,95,109,130,158,183,197,214,232,250,268,286,304,321,353 (all `setUrl(String)`)

## 5. `isEnabled(...)` on non-Gradle receivers

`enabled` is matched against `BuildCache.enabled`/`JacocoTaskExtension.enabled`, but every
receiver here is unrelated: `org.gradle.api.logging.Logger.isEnabled(LogLevel)`,
`org.jetbrains.kotlin.konan.target.HostManager.isEnabled(KonanTarget)`, or a KGP/AGP flag.
None is a migrated boolean property.

- kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/dependencies/NativeDependenciesDownloader.kt — enabled@61 (`logger.isEnabled(LogLevel.INFO)`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/kapt/Kapt3KotlinGradleSubplugin.kt — enabled@531
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/statistics/FusMetrics.kt — enabled@416
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/android/AndroidProjectHandler.kt — enabled@256 (AGP variant flag)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/KotlinNativeTarget.kt — enabled@48 (`HostManager.isEnabled`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/KotlinNativeTargetPreset.kt — enabled@135,159 (`HostManager.isEnabled`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/internal/PlatformLibrariesGenerator.kt — enabled@185
- native/kotlin-test-native-xctest/build.gradle.kts — enabled@102 (`hostManager.isEnabled(target.konanTarget)`)

## 6. Mixed false positives and compile-pass deferrals (per file)

Each entry combines the causes already described above (`getFile()` extension,
`Named.getName()`, read-only `getPath()`), plus a few KGP-owned APIs and Kotlin
`prop = value` assignments the scanner cannot type-check. The lazy assignments are valid
through the Kotlin DSL `assign` operator or will be reported by the `help`/`assemble`
compile passes; they are not removed accessors.

- kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/platformLibs/updateDefFileDependencies.kt — ignoreExitValue@160 (`setIgnoreExitValue(true)` on a konan build-tools exec wrapper, not a Gradle `Exec`)
- kotlin-native/runtime/build.gradle.kts — includes@215 (`inputFiles.setIncludes(...)` on the konan CompileToBitcode `inputFiles` DSL object, not `PatternFilterable`)
- kotlin-native/tools/degrade/degrade.init.gradle.kts — executable@170 (`file.setExecutable(true)` — `java.io.File`)
- libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/KotlinTaskConfigs.kt — excludes@76, includes@84 (KGP's own `override fun getExcludes()/getIncludes(): MutableSet<String>` declarations — `PatternFilterable` includes/excludes are not migrated)
- libraries/tools/kotlin-gradle-plugin-idea-proto/build.gradle.kts — executable@115 (`protocFile.setExecutable(true)` — `java.io.File`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/AppleXcodeTasks.kt — name@70 (`Named.getName`), file@599,602,606,607,608 (`getFile()` extension)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XCFrameworkTask.kt — name@149,216,294,461,495 (`Named.getName`), file@290 (`getFile()` extension)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/SwiftExport.kt — name@53 (`Named.getName`), file@114,191,321 (`getFile()` extension)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt — file@56,57,91,111,117,134 (`getFile()` extension), executable@100,106 (`exec.environment`/local `File.setExecutable`, not `ProcessForkOptions.executable`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/kotlinVariants.kt — name@33,38,80,116 / version@34 / module@36: `ModuleVersionIdentifierWithUnspecifiedValue : org.gradle.api.artifacts.ModuleVersionIdentifier` overriding `getName()/getVersion()/getModule()` (read-only `String`/`ModuleIdentifier`), flagged `MavenPublication` only via import
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/report/BuildReportsService.kt — tags@242 (`tags.remove(...)` on a local `MutableList`, not `StandardJavadocDocletOptions.tags`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/nodejs/NodeJsSetupTask.kt — file@38 (`getFile()` extension), executable@54 (`File.setExecutable` on the unpacked node binary)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/NpmDependency.kt — name@36 / version@38 (`override fun getName()/getVersion()` on a KGP dependency model, read-only `String`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/swc/SwcSetupTask.kt — file@40 (`getFile()` extension), executable@43 (`File.setExecutable`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/KotlinWasmNode.kt — file@58 (`getFile()` extension), path@94 (`Task.getPath()` read)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/karma/KotlinKarma.kt — path@107 (read), file@389,396,400,409,422,423,429 (`getFile()` extension)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/mocha/KotlinMocha.kt — path@71 (read), file@97,101 (`getFile()` extension)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/playwright/PlaywrightTestExecutor.kt — args@99 (`com.microsoft.playwright BrowserType.LaunchOptions.setArgs(...)`, a Playwright API)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/jvm/tasks/KotlinJvmRun.kt — args@146 / classpath@156: `override fun setArgs(...)`/`setClasspath(...)` **declarations** implementing the custom `KotlinJvmRunDsl` interface (the real `JavaExec` setter calls in their bodies were rewritten to `args.set(...)`/`classpath.setFrom(...)`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/DefaultCInteropSettings.kt — name@66 (`Named.getName`), file@97 (`getFile()` extension)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/NativeCompilerDownloader.kt — distributionType@90,278 (KGP `NativeDistributionTypeProvider.getDistributionType()` enum), url@134 (`setUrl(Object)` retained overload)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/CocoapodsExtension.kt — name@301,368 (`Named.getName`), file@131 (`getFile()` extension)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt — name@68,634,644,655,656,657,700 (`Named.getName`), file@362,610 (`getFile()` extension)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/toolchain/KotlinNativeBundleBuildService.kt — distributionType@154 (KGP enum getter)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenSetupTask.kt — file@45 (`getFile()` extension), executable@49 (`File.setExecutable`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/d8/D8SetupTask.kt — file@42 (`getFile()` extension), executable@46 (`File.setExecutable`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/AbstractKotlinCompileTool.kt — source@67, includes@76,81,82, excludes@79,85,86: KGP's own `override fun source()/setSource()/getIncludes()/getExcludes()` for the `KotlinCompileTool`/`PatternFilterable` interface (bodies already delegate to `sourceFiles.setFrom(...)`); not removed Gradle accessors
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/KotlinCompile.kt — source@517,520 (KGP `setSource`/`source` overrides as above); @419 unresolved-name read with no migrated owner
- wasm/wasm.tests/build.gradle.kts — executable@57 (`with(outputFile) { setExecutable(true) }` — `java.io.File`)

## 7. Test sources (`src/test`, `src/functionalTest`) — not compiled by `help`/`assemble`

These are unit/functional test sources, compiled by the `test`/`functionalTest` tasks, not
by `help` or `assemble`. The hits are either non-Gradle receivers or the same custom
`KotlinJvmRunDsl` interface methods. They do not affect the migration's verification tasks.

- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/abi/AbiValidationKmpIT.kt — enabled@205 (`HostManager().isEnabled(...)`)
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/apple/SwiftPMImportPopularSwiftPMDependenciesTests.kt — debug@171 (`options?.setDebug(true)` on a non-Gradle options object)
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/mpp/MppMetadataResolutionIT.kt — url@391,448 (`setUrl(Object)` overload)
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/testbase/testProjectsBuildScriptInjectionDsl.kt — url@32,33 (`setUrl(Object)` overload)
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/testbase/xcodeTestHelpers.kt — url@170 (`setUrl(String)` inside a String-template fixture)
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/KotlinCompileApiTest.kt — source@69,76 (KGP `KotlinCompileTool.setSource/source`)
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/KotlinCompileToolTest.kt — source@58,92,128 (KGP `KotlinCompileTool.setSource/source`)
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/KotlinJvmRunTest.kt — args@69 / classpath@149: calls to the custom `KotlinJvmRunDsl.setArgs(...)`/`setClasspath(...)` (the DSL receiver inside `mainRun { }`), not `JavaExec`
- libraries/tools/kotlin-gradle-plugin/src/test/kotlin/org/jetbrains/kotlin/gradle/statistics/TestLogger.kt — enabled@59 (`Logger.isEnabled` test stub)
- libraries/tools/kotlin-gradle-plugin/src/test/kotlin/org/jetbrains/kotlin/testhelpers/StubLogger.kt — enabled@287 (`Logger.isEnabled` test stub)
- repo/gradle-build-conventions/gradle-plugins-common/src/test/kotlin/GradlePluginTests.kt — url@43,67 (`setUrl(Object)` overload in a test)

## 8. Integration-test fixture projects (`src/test/resources/testProject/`)

These are standalone fixture builds executed by Gradle TestKit against pinned Gradle
versions chosen by each integration test — they are **not** configured or compiled by this
repo's main build under the preview distribution. Rewriting them to the lazy API would
break those tests on the older Gradle versions they target. The `enabled` hits are
`HostManager().isEnabled(...)`; the `url` hits are `setUrl(Object)`; `args` is an AGP/exec
value. Left as-is intentionally.

- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/cinterop-MetadataDependencyTransformation-kt-50952/p1/build.gradle.kts — enabled@23
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/cinterop-MetadataDependencyTransformation-kt-50952/p2/build.gradle.kts — enabled@20
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/commonize-kt-50847-cinterop-missing-in-supported-target/build.gradle.kts — enabled@20
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/differentClassloaders/jvm-app/build.gradle — url@35
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/differentClassloaders/mpp-lib/build.gradle — url@22
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/kotlin-js-browser-project/app/build.gradle.kts — args@65
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/native-apple-devices-common/common-ios/lib/build.gradle.kts — url@37
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/native-apple-devices-common/common-tvos/lib/build.gradle.kts — url@37
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/native-apple-devices-common/common-watchos/lib/build.gradle.kts — url@49

## 9. KGP plugin source pinned to Gradle API 7.6 (intentionally left on the old API)

These additional files under `libraries/tools/kotlin-gradle-plugin/src/` are flagged by the
scanner but compile against the pinned Gradle 7.6 API (see the note in the header), so the
old non-lazy accessors are correct here and must stay:

- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/yarn/YarnBasics.kt — args@60,63: `org.gradle.process.ExecSpec.setArgs(...)` exists on Gradle 7.6
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/TasksOutputsBackup.kt — file@99: KGP's own `Provider<…>.getFile()` extension (fileUtils.kt)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/testing/KotlinAggregateExecutionSource.kt — name@33: `override fun getName()` for `org.gradle.api.Named` (read-only String)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/internal/compilerRunner/native/KotlinNativeToolRunner.kt — systemProperties@75: a local `val systemProperties = System.getProperties()` (JDK API, not `JavaForkOptions.systemProperties`)
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/EmbedAndSignTaskTests.kt — file@53: KGP's own `Provider<RegularFile>.getFile()` extension (functionalTest, also 7.6-pinned)
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/InvokeWhenCreatedTest.kt — name@27: `override fun getName()` for `org.gradle.api.Named`
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/ReportDataTest.kt — tags@47: `StatisticData.getTags()` (KGP build-statistics type), not `StandardJavadocDocletOptions.tags`
