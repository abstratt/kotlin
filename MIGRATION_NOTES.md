# Migration Notes — residual scanner hits, reviewed

The data-driven build-script migration rewrote the real lazy-property call sites
(see the commit diff: 10 Category-C `+=` mutations on now-`ListProperty`/`SetProperty`
`jvmArgumentProviders` / `excludePatterns` were converted to `.add()` / `.addAll()`).

Everything below is what the scanner still flags after that rewrite. Each entry was
reviewed against the receiver type. They fall into three buckets:

- **False positive** — the receiver is not a migrated Gradle type (a custom Kotlin
  extension, a `Named`/`Describable` override returning `String`, a JDK/AGP/KGP type, a
  plain `MutableList`, or an integration-test fixture not built by this migration). Left
  unchanged.
- **Deferred to tasks 07/08 (compile-driven)** — genuine `prop = value` assignments
  (Category D) and collection ops (Category E) on now-lazy properties in ordinary `.kt`
  source. Task 06 is detect-only for these; the Kotlin compiler in tasks 07/08 pinpoints
  which need `.set()`/`.setFrom()`/`.add()`/`.put()`.

No Category-A confirmed removed-accessor sites and no real Category-B getter sites remain.

---

## A. `isEnabled(...)` / `isVersion()` — not a Gradle property (15 hits, 14 files) — false positives

Cat-A matches the bare names `isEnabled`/`isVersion`. Every hit here is a call on a
non-Gradle receiver: `HostManager().isEnabled(KonanTarget)`, `Kapt3GradleSubplugin.isEnabled(project)`,
a project `Logger.isEnabled(LogLevel)`, or a test stub logger — none are
`BuildCache.enabled` or `JacocoTaskExtension.enabled`. Left unchanged.

- kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/dependencies/NativeDependenciesDownloader.kt :61 (`logger.isEnabled(LogLevel.INFO)`)
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/abi/AbiValidationKmpIT.kt :205 (`HostManager().isEnabled`)
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/cinterop-MetadataDependencyTransformation-kt-50952/p1/build.gradle.kts :23 (`HostManager().isEnabled`)
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/cinterop-MetadataDependencyTransformation-kt-50952/p2/build.gradle.kts :20 (`HostManager().isEnabled`)
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/commonize-kt-50847-cinterop-missing-in-supported-target/build.gradle.kts :20 (`HostManager().isEnabled`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/kapt/Kapt3KotlinGradleSubplugin.kt :531 (`Kapt3GradleSubplugin.isEnabled(project)`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/statistics/FusMetrics.kt :416 (`HostManager().isEnabled`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/android/AndroidProjectHandler.kt :256 (`Kapt3GradleSubplugin.isEnabled(project)`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/KotlinNativeTarget.kt :48 (`hostManager.isEnabled`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/KotlinNativeTargetPreset.kt :135,159 (`hostManager.isEnabled`)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/internal/PlatformLibrariesGenerator.kt :185 (`hostManager.isEnabled`)
- libraries/tools/kotlin-gradle-plugin/src/test/kotlin/org/jetbrains/kotlin/gradle/statistics/TestLogger.kt :59 (test stub `isEnabled`)
- libraries/tools/kotlin-gradle-plugin/src/test/kotlin/org/jetbrains/kotlin/testhelpers/StubLogger.kt :287 (test stub `isEnabled`)
- native/kotlin-test-native-xctest/build.gradle.kts :102 (`HostManager().isEnabled`)

## B. Category-B getter false positives (227 hits)

### B1. Custom `Provider<RegularFile|Directory>.getFile()` extension (128 hits, 63 files)

`libraries/.../gradle/utils/fileUtils.kt:123,126` defines
`internal fun Provider<RegularFile>.getFile(): File = get().asFile` and the `Provider<Directory>`
overload. Every `…getFile()` hit calls this repo-local extension on a file/dir provider; it
is not Gradle `PublicationArtifact.getFile()`. Left unchanged.

- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/utils/fileUtils.kt :123,126 (the extension definitions themselves)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/KotlinLLDBScript.kt :51,52
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/AppleXcodeTasks.kt :599,602,606,607,608
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/CheckXcodeTargetsConfigurationTask.kt :200,220,236,260
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XCFrameworkTask.kt :290
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XcodeVersionTask.kt :50,103
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/SwiftExport.kt :114,191,321
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/internal/SwiftExportAction.kt :60,78
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/BuildSPMSwiftExportPackage.kt :95,106,108,129,165
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/GenerateSPMPackageFromSwiftExport.kt :67,79,88,100,132,145
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/MergeStaticLibrariesTask.kt :42
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/SwiftExportTask.kt :81
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/ComputeLocalPackageDependencyInputFiles.kt :57
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/SwiftImportSetupAction.kt :809
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt :56,57,91,111,117,134
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/xcodeIntegrations.kt :127,229
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/uklibs/publication/ArchiveUklibTask.kt :72,73,79,80
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/AbstractSetupTask.kt :122,123
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/nodejs/NodeJsExec.kt :89
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/nodejs/NodeJsSetupTask.kt :38
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/Npm.kt :28,138
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/NpmProject.kt :129
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/PublicPackageJsonTask.kt :79
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/resolver/KotlinCompilationNpmResolution.kt :150
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/tasks/KotlinToolingSetupTask.kt :65,73
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/swc/SwcEnvSpec.kt :33
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/swc/SwcSetupTask.kt :40
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/KotlinWasmNode.kt :58
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/WebpackBundleKotlinJsTests.kt :101
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/karma/KotlinKarma.kt :389,396,400,409,422,423,429
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/mocha/KotlinMocha.kt :97,101
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/typescript/TypeScriptValidationTask.kt :99
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpack.kt :290
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/yarn/YarnSetupTask.kt :37
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/yarn/YarnWorkspaces.kt :28,97
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/DefaultCInteropSettings.kt :97
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/CocoapodsExtension.kt :131
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt :362,610
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/DefFileTask.kt :37,41
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/DummyFrameworkTask.kt :69,100,109,126,150
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/PodBuildTask.kt :92
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/PodSetupBuildTask.kt :57
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/PodspecTask.kt :130
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/tasks/FatFrameworkTask.kt :183
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/tasks/KotlinNativeTasks.kt :1004
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenEnvSpec.kt :36
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenExec.kt :128
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenSetupTask.kt :45
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenWorkAction.kt :33,35,37
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/d8/D8EnvSpec.kt :57
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/d8/D8SetupTask.kt :42
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/internal/WasmBinaryTransform.kt :200
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/nodejs/WasmNodeJsRootPlugin.kt :129
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/nodejs/WasmNpmTooling.kt :47,49
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/web/nodejs/BaseNodeJsEnvSpec.kt :44
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/web/nodejs/NodeJsRootPluginApplier.kt :196
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/web/yarn/BaseYarnRootEnvSpec.kt :72
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/Kotlin2JsCompile.kt :211,351
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/KotlinCompile.kt :419
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/TasksOutputsBackup.kt :99
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/EmbedAndSignTaskTests.kt :53,82,86,90,91,113,121,154,158,234,259
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/utils/ApplyEmbedAndSignEnvironment.kt :16,17
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/util/buildProject.kt :192

### B2. `Named.getName()` / enum & custom-type `getName()` returning `String` (75 hits, 40 files)

`org.gradle.api.Named.getName()` returns `String` and is not lazy-migrated. Every hit is
either an `override fun getName(): String` on a `Named`/component/attribute implementation,
or `.getName()` on a Kotlin enum/value type (`NativeBuildType`, `KotlinPlatformType`,
`KonanTarget`, cocoapods pod name, etc.). The scanner guessed `IvyArtifact.name` only from
unrelated imports. Left unchanged.

- kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/bitcode/CompileToBitcodePlugin.kt :183,433
- kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/gradle/plugin/konan/tasks/KonanCompileTask.kt :52
- kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/konan/target/TargetWithSanitizer.kt :24
- kotlin-native/performance/buildSrc/src/main/kotlin/benchmark/SwiftBenchmarkingPlugin.kt :63
- libraries/reflect/build.gradle.kts :115
- libraries/tools/kotlin-compose-compiler/src/common/kotlin/org/jetbrains/kotlin/compose/compiler/gradle/ComposeFeatureFlags.kt :27,38
- libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/KotlinCompilation.kt :318
- libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/KotlinPlatformType.kt :69
- libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/KotlinTarget.kt :163
- libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/NativeBinaryTypes.kt :45
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/dsl/KotlinNativeBinaryContainer.kt :54,149,152,164
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/KotlinSoftwareComponent.kt :46,191
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/KotlinTargetSoftwareComponentImpl.kt :172
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/AppleXcodeTasks.kt :70
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XCFrameworkTask.kt :149,216,294,461,495
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/SwiftExport.kt :53
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/internal/SwiftExportedDependency.kt :35,45
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/external/ExternalKotlinTargetComponent.kt :51
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/external/ExternalKotlinTargetSoftwareComponent.kt :59
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/kotlinVariants.kt :33,38,80,116
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/sources/DefaultKotlinSourceSet.kt :71
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/KotlinJsCompilerAttribute.kt :19,23
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/KotlinWasmCompilerAttribute.kt :18,22
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/ir/KotlinJsBrowserTestImpl.kt :35
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/ir/KotlinJsIrSubTarget.kt :42
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/NpmDependency.kt :36
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpackRule.kt :66,148,154,156
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/DefaultCInteropSettings.kt :66
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/NativeBinaries.kt :151
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/CocoapodsExtension.kt :301,368
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt :68,634,644,655,656,657,700
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/testing/KotlinAggregateExecutionSource.kt :33,65
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/InvokeWhenCreatedTest.kt :27
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/ReportDataTest.kt :154
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/SwiftExportUnitTests.kt :211
- libraries/tools/kotlin-gradle-plugin/src/gradle811/kotlin/org/jetbrains/kotlin/gradle/plugin/diagnostics/ProblemsReporterG811.kt :70,78,85
- libraries/tools/kotlin-gradle-plugin/src/gradle88/kotlin/org/jetbrains/kotlin/gradle/plugin/diagnostics/ProblemsReporterG88.kt :70,78,85
- repo/gradle-build-conventions/binary-compatibility-extended/src/main/kotlin/targets/BcvTarget.kt :73
- repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/KotlinModuleMetadataVersionBasedSkippingTransformer.kt :43
- repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/plugins/CustomVariantPublishingDsl.kt :184,192,209

### B3. `Describable.getDisplayName()` overrides returning `String` (8 hits, 7 files)

`override fun getDisplayName(): String` on test descriptors / `ValueSource` / problem
reporters / diagnostics. `getDisplayName(): String` is not a migrated property. Left unchanged.

- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/testing/TCServiceMessagesClient.kt :450
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/internal/CustomPropertiesFileValueSource.kt :39
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/jvm/tasks/KotlinJvmTest.kt :44
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/ReportDataTest.kt :152,155
- libraries/tools/kotlin-gradle-plugin/src/gradle811/kotlin/org/jetbrains/kotlin/gradle/plugin/diagnostics/ProblemsReporterG811.kt :71
- libraries/tools/kotlin-gradle-plugin/src/gradle88/kotlin/org/jetbrains/kotlin/gradle/plugin/diagnostics/ProblemsReporterG88.kt :71
- repo/kotlin-build-helpers/src/localProperties.kt :26

### B4. `getPath()` overrides returning `String` (5 hits, 5 files)

`override fun getPath(): String` on JS/Wasm test framework runners (their own `path`
concept). `Task.getPath()` is `String` and not migrated. Left unchanged.

- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/RequiresNpmDependenciesTask.kt :28
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/KotlinWasmD8.kt :80
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/KotlinWasmNode.kt :94
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/karma/KotlinKarma.kt :107
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/mocha/KotlinMocha.kt :71

### B5. Custom `StatisticData.getTags()` (4 hits, 2 files)

`getTags()` here returns the KGP report model's `Set<StatTag>`, not
`StandardJavadocDocletOptions.tags`. Left unchanged.

- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/report/BuildReportsService.kt :242
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/ReportDataTest.kt :47,48,49

### B6. Custom `NativeDistributionTypeProvider.getDistributionType()` (3 hits, 2 files)

Receiver is the KGP `NativeDistributionTypeProvider`; returns the KGP `NativeDistributionType`
enum, unrelated to any Gradle accessor. Left unchanged.

- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/NativeCompilerDownloader.kt :90,278
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/toolchain/KotlinNativeBundleBuildService.kt :154

### B7. Custom coordinate `getVersion()` overrides (2 hits, 2 files)

`override fun getVersion()` on KGP coordinate/dependency holders (`kotlinVariants.kt` returns
`ModuleVersionIdentifier.version`; `NpmDependency` returns its own `version`). Not
`MavenPublication.version`/`DeploymentDescriptor.version`; the `kotlinVariants.kt` hit is the
import-only `[CONFIRMED: MavenPublication]` case described in the task — the receiver is the
module coordinate object, not a `MavenPublication`. Left unchanged.

- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/kotlinVariants.kt :34
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/NpmDependency.kt :38

### B8. `PatternFilterable.getIncludes()/getExcludes()` overrides returning `MutableSet<String>` (4 hits, 2 files)

`AbstractKotlinCompileTool` and the KGP task-config interface override
`getIncludes()`/`getExcludes()` from `PatternFilterable`, which return `MutableSet<String>`
and are not lazy-migrated. Left unchanged.

- libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/KotlinTaskConfigs.kt :76,84
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/AbstractKotlinCompileTool.kt :76,79

### B9. JDK `System.getProperties()` (1 hit, 1 file)

`System.getProperties()` — JDK API, not a Gradle accessor. Left unchanged.

- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/internal/compilerRunner/native/KotlinNativeToolRunner.kt :75

### B10. Custom `getModule()` override returning `ModuleIdentifier` (1 hit, 1 file)

`override fun getModule(): ModuleIdentifier = object : ModuleIdentifier { … }` — a KGP
coordinate object, not a migrated Gradle accessor. Left unchanged.

- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/kotlinVariants.kt :36

## C. Category-C residuals (9 hits, 8 files)

### C1. npm install task `args` is a plain `MutableList` (1 hit) — false positive

`build.gradle.kts:849` `args += listOf(…)` configures `npmInstallTaskProvider`, i.e.
`KotlinNpmInstallTask`, whose `args` field is `MutableList<String>`
(`…/js/npm/tasks/KotlinNpmInstallTask.kt:31`), not a Gradle `ListProperty`. `+=` is the
standard Kotlin list operator. Left unchanged.

- build.gradle.kts :849

### C2. Integration-test fixtures and embedded build-script strings (8 hits, 7 files) — out of scope

These are not part of the build under migration. The `Kotlin2JsGradlePluginIT.kt` /
`KaptAndroidIT.kt` hits are build-script snippets inside Kotlin string literals (the `|`
margin-prefixed test inputs). The `testProject/**` files are standalone fixture projects the
KGP integration-test harness runs against its own provisioned Gradle/AGP. Their `excludes +=`
are Android `packaging.resources.excludes` (an AGP `MutableSet`), and `jpms-module`'s
`options.compilerArgs += […]` runs under the fixture's pinned Gradle. Rewriting test inputs
would corrupt the assertions. Left unchanged.

- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/Kotlin2JsGradlePluginIT.kt :98,371
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/android/KaptAndroidIT.kt :101
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/AndroidSimpleComposeApp/build.gradle.kts :44
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/JBComposeApp/composeApp/build.gradle.kts :56
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/kapt2/android-databinding/app/build.gradle :34
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/kapt2/android-databinding/library/build.gradle :31
- libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/kapt2/jpms-module/build.gradle :34

## D. Category-D assignments — deferred to tasks 07/08 (compile-driven) (32 hits, 16 files)

`prop = value` assignments to now-lazy Gradle properties, all in ordinary `.kt` source where
the Kotlin DSL `=` assign convenience is not in effect. Task 06 is detect-only for these
(`apply_migrations.py` never rewrites Cat-D); the compiler in tasks 07/08 will flag the ones
needing `.set()`/`.setFrom()` and leave any that still type-check. Property each touches:

- kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/ExecLlvm.kt :19 — `ForkOptions.executable` (scalar)
- kotlin-native/performance/buildSrc/src/main/kotlin/RunKotlinNativeTask.kt :31 `BaseExecSpec.standardOutput`, :145 `ProcessForkOptions.executable`
- kotlin-native/performance/buildSrc/src/main/kotlin/SwiftBuildTask.kt :81 — `BaseExecSpec.standardOutput`
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/exec.kt :39,40 — `BaseExecSpec.standardOutput`/`errorOutput`
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/publishing/Publishing.kt :152 — `MavenPublication.artifactId` (scalar)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpackRunner.kt :107,113 `BaseExecSpec.standardOutput`/`errorOutput`, :131 `ExecSpec.args` (list)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/jvm/KotlinJvmBinariesDsl.kt :342 `CreateStartScripts.classpath`, :345 `applicationName`, :347 `executableDir`, :348 `defaultJvmOpts`
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/dependencyResolutionTests/MavenRepositories.kt :26 — `UrlArtifactRepository.url` (test helper)
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/diagnosticsTests/AndroidPublicationNotConfiguredTest.kt :57,58,59 — `MavenPublication.groupId`/`artifactId`/`version` (test)
- libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/utils/processes/ExecAsyncHandleTest.kt :64,65,91,92 `BaseExecSpec.standardOutput`/`errorOutput`/`standardInput`, :146,250 `ProcessForkOptions.executable` (functional test)
- repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/LibrariesCommon.kt :57 — `AbstractCompile.classpath` (file_collection, expect `.setFrom()`)
- repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/localDependencies.kt :57 — `UrlArtifactRepository.url`
- repo/gradle-build-conventions/gradle-plugins-common/src/main/kotlin/gradle/GradleCommon.kt :893 — `classpath = classpath.filter {…}` (file_collection self-reference; needs `.setFrom(classpath.filter…)`)
- repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/ProjectTestsExtension.kt :261 — `JavaExecSpec.args` (list)
- repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/generalTestTask.kt :113 `Test.classpath`, :114 `Test.testClassesDirs`, :277 `Test.maxParallelForks`
- repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/testCodebaseTask.kt :52 — `Test.testClassesDirs` (file_collection)

## E. Category-E collection ops — deferred to tasks 07/08 (compile-driven) (18 hits, 15 files)

`.remove`/`.removeAll`/`.filterKeys` calls; these methods do not exist on the lazy
`List`/`Set`/`MapProperty` replacements, so the genuine ones become compile errors that tasks
07/08 resolve (typically by resolving with `.get()` first, or restructuring). Property/receiver:

- analysis/analysis-tools/deprecated-k1-frontend-internals-for-ide-generated/build.gradle.kts :14 — `CompileOptions.compilerArgs.remove(…)` (ListProperty)
- libraries/tools/abi-validation/kgp-integration-tests/build.gradle.kts :10 — `Test/JavaForkOptions.environment.remove(…)` (MapProperty)
- libraries/tools/kotlin-gradle-plugin-integration-tests/build.gradle.kts :393 — `…environment.remove(…)` (MapProperty)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/compilerRunner/CompilerSystemPropertiesService.kt :52 — `properties.remove(it)` (receiver to be confirmed by compiler; likely a local map snapshot)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/kapt/Kapt3KotlinGradleSubplugin.kt :371 — `CompileOptions.compilerArgumentProviders.removeAll(…)` (ListProperty)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/ComputeLocalPackageDependencyInputFiles.kt :85 — `ProcessForkOptions.environment.remove(it)` (MapProperty)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/FetchSyntheticImportProjectPackages.kt :132 — `ProcessForkOptions.environment.remove(key)`
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt :155,164 — `ProcessForkOptions.environment.remove(it)`
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/report/BuildReportsService.kt :376,377 — `tags.remove(…)` on the KGP `StatTag` set (false positive, not a Gradle property)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/tasks/KotlinNativeTest.kt :97 — `environment.filterKeys(…)` inside a getter override (resolve once compiled)
- libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/internal/compilerRunner/native/KotlinNativeToolRunner.kt :121 — `spec.environment.remove(it)` (ProcessForkOptions.environment)
- native/native.tests/klib-compatibility/build.gradle.kts :139,140 — `JavaForkOptions.systemProperties.remove(…)` (MapProperty)
- repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/generalTestTask.kt :258 — `TestFilter.excludePatterns.removeAll(…)` (SetProperty)
- repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/nativeTest.kt :451 — `JavaForkOptions.systemProperties.filterKeys {…}` (MapProperty)
- repo/gradle-build-conventions/test-data-manager-convention/src/main/kotlin/test-data-manager.gradle.kts :113 — `systemProperties = testTask.systemProperties.filterKeys {…}` (MapProperty read + assign)
