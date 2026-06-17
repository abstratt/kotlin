# Migration Notes

Task 06 (data-driven build-script migration) for distro pair `g951-to-PAPI-20260609`
(baseline Gradle 9.5.1 → Provider API preview).

This file is the curated record of every site the scanner flagged. Hits that needed a
mechanical rewrite at a receiver the scanner could pin to a migrated Gradle type were applied
directly (see **Applied in task 06**). Everything still listed below is either a genuine
false positive (the receiver is a Kotlin/KGP domain type, a JDK type, or an integration-test
fixture that is not part of this build) or a real site whose correct rewrite depends on
compiler context this repo only produces once the `kotlin-gradle-plugin*` modules and
convention plugins are compiled against the preview distribution — i.e. tasks 07/08. Those
deferrals are noted with the specific reason per group.

> The Kotlin repository is overwhelmingly application source whose own property names
> (`name`, `version`, `value`, `module`, `environment`, `systemProperties`, `args`,
> `excludes`, `tags`, `enabled`, …) collide with the renamed Gradle accessors. The scanner
> restricts to files importing `org.gradle`, but an `import` elsewhere in a file does not make
> a same-named method on a Kotlin class a Gradle accessor — most Category A/B hits below are
> that collision.

## Applied in task 06

Three config-time collection ops on confirmed Gradle lazy properties (`.remove` has no
operator and no surviving form, so it is rewritten to the `set(get() - …)` shape):

- `analysis/analysis-tools/deprecated-k1-frontend-internals-for-ide-generated/build.gradle.kts:14`
  — `tasks.withType<JavaCompile> { options.compilerArgs.remove("-Werror") }`; `CompileOptions.compilerArgs`
  is now `ListProperty<String>` → `options.compilerArgs.set(options.compilerArgs.get() - "-Werror")`.
- `libraries/tools/kotlin-gradle-plugin-integration-tests/build.gradle.kts:393`
  — `tasks.withType<Test>().configureEach { environment.remove("KONAN_DATA_DIR") }`; `ProcessForkOptions.environment`
  is now `MapProperty<String, Any>` → `environment.set(environment.get() - "KONAN_DATA_DIR")`.
- `libraries/tools/abi-validation/kgp-integration-tests/build.gradle.kts:10`
  — `projectTests { testTask { environment.remove("KONAN_DATA_DIR") } }` (body receiver is `Test`) → same `set(get() - key)` rewrite.

## A. Category A — `isEnabled(...)` / `showInfo` on non-Gradle receivers (false positives)

The scanner maps `is*`/`set*` removals of `BuildCache.enabled` / `JacocoTaskExtension.enabled`.
None of these call sites is either type:

- every `isEnabled(...)` is `org.jetbrains.kotlin.konan.target.HostManager.isEnabled(KonanTarget)`,
  `Kapt3GradleSubplugin.isEnabled(Project)`, or an `override fun isEnabled(level: LogLevel?)` on a
  Kotlin test `Logger` stub — none is a Gradle boolean property accessor;
- `showInfo = logger.isEnabled(...)` assigns a property on Kotlin's own `DependencyProcessor`, and
  reads `org.gradle.api.logging.Logger.isEnabled(LogLevel)` (not a removed accessor).

Sites:
- `kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/dependencies/NativeDependenciesDownloader.kt` (line 61)
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/abi/AbiValidationKmpIT.kt` (line 205)
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/cinterop-MetadataDependencyTransformation-kt-50952/p1/build.gradle.kts` (line 23)
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/cinterop-MetadataDependencyTransformation-kt-50952/p2/build.gradle.kts` (line 20)
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/commonize-kt-50847-cinterop-missing-in-supported-target/build.gradle.kts` (line 20)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/kapt/Kapt3KotlinGradleSubplugin.kt` (line 531 — `Kapt3GradleSubplugin.isEnabled(project)`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/statistics/FusMetrics.kt` (line 416 — `HostManager().isEnabled`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/android/AndroidProjectHandler.kt` (line 256 — `Kapt3GradleSubplugin.isEnabled`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/KotlinNativeTarget.kt` (line 48 — `hostManager.isEnabled`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/KotlinNativeTargetPreset.kt` (lines 135, 159 — `HostManager().isEnabled`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/internal/PlatformLibrariesGenerator.kt` (line 185 — `HostManager().isEnabled`)
- `libraries/tools/kotlin-gradle-plugin/src/test/kotlin/org/jetbrains/kotlin/gradle/statistics/TestLogger.kt` (line 59 — `override fun isEnabled(level: LogLevel?)`)
- `libraries/tools/kotlin-gradle-plugin/src/test/kotlin/org/jetbrains/kotlin/testhelpers/StubLogger.kt` (line 287 — `override fun isEnabled(level: LogLevel?)`)
- `native/kotlin-test-native-xctest/build.gradle.kts` (line 102 — `hostManager.isEnabled`)

## B. Category B — `get<Prop>()` reads on KGP/Konan domain types and KGP task properties

Two natures, both deferred:

1. **Declaration-site collisions (false positives).** `override fun getName()`, `override fun getVersion()`,
   `override fun getValue()`, `override fun getModule()` etc. that *declare* a method on a Kotlin/KGP class
   (`KotlinVariant`, `KonanCompileTask`, `TargetWithSanitizer`, `CompileToBitcode` artifact, a `Transformer`,
   a `ValueSource`, attribute `compatibilityRules`, …). They are flagged only because the file imports some
   `org.gradle.api.publish.*` type. The single `[CONFIRMED]` Cat-B hit — `kotlinVariants.kt:34`
   `override fun getVersion() = moduleCoordinates.version ?: …` — is exactly this: it is the declaration of a
   `KotlinVariant`'s own `getVersion()`, not a call on `MavenPublication`.

2. **Genuine getter reads on KGP-defined task/extension properties** whose return type became `Provider`/`Property`.
   Whether a given read needs `.get()` (consumed as a plain `T`) or already flows into a `Provider`-accepting API
   depends on the consumer, which is only resolvable by the compiler. The `kotlin-gradle-plugin`,
   `kotlin-gradle-plugin-api`, `kotlin-compose-compiler`, `kotlin-native/build-tools` and the
   `repo/gradle-build-conventions` plugins are all compiled by this build against the preview API, so every
   real read of this kind manifests as a compile error in task 07 — that is where they are resolved with the
   types in hand. (This is the scanner blind spot documented in CONTEXT.md.)

Sites (deferred to task 07/08):
- `kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/bitcode/CompileToBitcodePlugin.kt` (lines 183, 433)
- `kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/gradle/plugin/konan/tasks/KonanCompileTask.kt` (line 52)
- `kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/konan/target/TargetWithSanitizer.kt` (line 24)
- `kotlin-native/performance/buildSrc/src/main/kotlin/benchmark/SwiftBenchmarkingPlugin.kt` (line 63)
- `libraries/reflect/build.gradle.kts` (line 115 — `override fun getName()` on a shadow `Transformer`)
- `libraries/tools/kotlin-compose-compiler/src/common/kotlin/org/jetbrains/kotlin/compose/compiler/gradle/ComposeFeatureFlags.kt` (lines 27, 38)
- `libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/KotlinCompilation.kt` (line 318)
- `libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/KotlinPlatformType.kt` (line 69)
- `libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/KotlinTarget.kt` (line 163)
- `libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/NativeBinaryTypes.kt` (line 45)
- `libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/KotlinTaskConfigs.kt` (lines 76, 84)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/dsl/KotlinNativeBinaryContainer.kt` (lines 54, 149, 152, 164)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/testing/TCServiceMessagesClient.kt` (line 450)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/internal/CustomPropertiesFileValueSource.kt` (line 39)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/KotlinLLDBScript.kt` (lines 51, 52)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/KotlinSoftwareComponent.kt` (lines 46, 191)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/KotlinTargetSoftwareComponentImpl.kt` (line 172)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/AppleXcodeTasks.kt` (lines 70, 599, 602, 606, 607, 608)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/CheckXcodeTargetsConfigurationTask.kt` (lines 200, 220, 236, 260)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XCFrameworkTask.kt` (lines 149, 216, 290, 294, 461, 495)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XcodeVersionTask.kt` (lines 50, 103)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/SwiftExport.kt` (lines 53, 114, 191, 321)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/internal/SwiftExportAction.kt` (lines 60, 78)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/internal/SwiftExportedDependency.kt` (lines 35, 45)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/BuildSPMSwiftExportPackage.kt` (lines 95, 106, 108, 129, 165)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/GenerateSPMPackageFromSwiftExport.kt` (lines 67, 79, 88, 100, 132, 145)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/MergeStaticLibrariesTask.kt` (line 42)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/SwiftExportTask.kt` (line 81)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/ComputeLocalPackageDependencyInputFiles.kt` (line 57)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/SwiftImportSetupAction.kt` (line 809)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt` (lines 56, 57, 91, 111, 117, 134)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/xcodeIntegrations.kt` (lines 127, 229)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/external/ExternalKotlinTargetComponent.kt` (line 51)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/external/ExternalKotlinTargetSoftwareComponent.kt` (line 59)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/kotlinVariants.kt` (lines 33, 34, 36, 38, 80, 116 — `override fun getName()/getVersion()/getModule()` declarations on `KotlinVariant`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/uklibs/publication/ArchiveUklibTask.kt` (lines 72, 73, 79, 80)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/sources/DefaultKotlinSourceSet.kt` (line 71)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/report/BuildReportsService.kt` (line 242)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/AbstractSetupTask.kt` (lines 122, 123)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/KotlinJsCompilerAttribute.kt` (lines 19, 23)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/KotlinWasmCompilerAttribute.kt` (lines 18, 22)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/ir/KotlinJsBrowserTestImpl.kt` (line 35)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/ir/KotlinJsIrSubTarget.kt` (line 42)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/nodejs/NodeJsExec.kt` (line 89)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/nodejs/NodeJsSetupTask.kt` (line 38)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/Npm.kt` (lines 28, 138)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/NpmDependency.kt` (lines 36, 38)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/NpmProject.kt` (line 129)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/PublicPackageJsonTask.kt` (line 79)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/RequiresNpmDependenciesTask.kt` (line 28)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/resolver/KotlinCompilationNpmResolution.kt` (line 150)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/tasks/KotlinToolingSetupTask.kt` (lines 65, 73)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/swc/SwcEnvSpec.kt` (line 33)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/swc/SwcSetupTask.kt` (line 40)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/KotlinWasmD8.kt` (line 80)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/KotlinWasmNode.kt` (lines 58, 94)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/WebpackBundleKotlinJsTests.kt` (line 101)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/karma/KotlinKarma.kt` (lines 107, 389, 396, 400, 409, 422, 423, 429)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/mocha/KotlinMocha.kt` (lines 71, 97, 101)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/typescript/TypeScriptValidationTask.kt` (line 99)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpack.kt` (line 290)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpackRule.kt` (lines 66, 148, 154, 156)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/yarn/YarnSetupTask.kt` (line 37)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/yarn/YarnWorkspaces.kt` (lines 28, 97)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/jvm/tasks/KotlinJvmTest.kt` (line 44)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/DefaultCInteropSettings.kt` (lines 66, 97)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/NativeBinaries.kt` (line 151)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/NativeCompilerDownloader.kt` (lines 90, 278)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/CocoapodsExtension.kt` (lines 131, 301, 368)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt` (lines 68, 362, 610, 634, 644, 655, 656, 657, 700)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/DefFileTask.kt` (lines 37, 41)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/DummyFrameworkTask.kt` (lines 69, 100, 109, 126, 150)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/PodBuildTask.kt` (line 92)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/PodSetupBuildTask.kt` (line 57)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/PodspecTask.kt` (line 130)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/tasks/FatFrameworkTask.kt` (line 183)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/tasks/KotlinNativeTasks.kt` (line 1004)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/toolchain/KotlinNativeBundleBuildService.kt` (line 154)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenEnvSpec.kt` (line 36)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenExec.kt` (line 128)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenSetupTask.kt` (line 45)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenWorkAction.kt` (lines 33, 35, 37)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/d8/D8EnvSpec.kt` (line 57)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/d8/D8SetupTask.kt` (line 42)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/internal/WasmBinaryTransform.kt` (line 200)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/nodejs/WasmNodeJsRootPlugin.kt` (line 129)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/nodejs/WasmNpmTooling.kt` (lines 47, 49)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/web/nodejs/BaseNodeJsEnvSpec.kt` (line 44)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/web/nodejs/NodeJsRootPluginApplier.kt` (line 196)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/web/yarn/BaseYarnRootEnvSpec.kt` (line 72)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/AbstractKotlinCompileTool.kt` (lines 76, 79)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/Kotlin2JsCompile.kt` (lines 211, 351)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/KotlinCompile.kt` (line 419)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/TasksOutputsBackup.kt` (line 99)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/testing/KotlinAggregateExecutionSource.kt` (lines 33, 65)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/utils/fileUtils.kt` (lines 123, 126)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/internal/compilerRunner/native/KotlinNativeToolRunner.kt` (line 75)
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/EmbedAndSignTaskTests.kt` (lines 53, 82, 86, 90, 91, 113, 121, 154, 158, 234, 259)
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/InvokeWhenCreatedTest.kt` (line 27)
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/ReportDataTest.kt` (lines 47, 48, 49, 152, 154, 155)
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/SwiftExportUnitTests.kt` (line 211)
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/utils/ApplyEmbedAndSignEnvironment.kt` (lines 16, 17)
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/util/buildProject.kt` (line 192)
- `libraries/tools/kotlin-gradle-plugin/src/gradle811/kotlin/org/jetbrains/kotlin/gradle/plugin/diagnostics/ProblemsReporterG811.kt` (lines 70, 71, 78, 85)
- `libraries/tools/kotlin-gradle-plugin/src/gradle88/kotlin/org/jetbrains/kotlin/gradle/plugin/diagnostics/ProblemsReporterG88.kt` (lines 70, 71, 78, 85)
- `repo/gradle-build-conventions/binary-compatibility-extended/src/main/kotlin/targets/BcvTarget.kt` (line 73)
- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/KotlinModuleMetadataVersionBasedSkippingTransformer.kt` (line 43)
- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/plugins/CustomVariantPublishingDsl.kt` (lines 184, 192, 209)
- `repo/kotlin-build-helpers/src/localProperties.kt` (line 26)

## C. Category C — operator mutations

### C1. Kotlin DSL `+=` that survives migration — left unchanged

`prop += element` / `prop += listOf(..)` on a `ListProperty`/`SetProperty` keeps compiling through the
`org.gradle.kotlin.dsl` `plusAssign` extensions (auto-imported in `.gradle.kts`). Per MIGRATION_RULES,
these must **not** be rewritten to `.add(..)`. No `-=`/`<<` appears in any of these.

- `build.gradle.kts` (line 849 — `args += listOf(...)` on `JavaExec`)
- `libraries/kotlin.test/build.gradle.kts` (line 331 — `filter.excludePatterns += "*ContributorTest"` on a `Test` `TestFilter`)
- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/share-foreign-java-nullability-annotations.gradle.kts` (line 29 — `jvmArgumentProviders += CommandLineArgumentProvider { … }`)
- `repo/gradle-build-conventions/java-flight-recorder/src/main/kotlin/java-flight-recorder.gradle.kts` (line 19 — `testTask.jvmArgumentProviders += …`)
- `repo/gradle-build-conventions/test-data-manager-convention/src/main/kotlin/test-data-manager.gradle.kts` (line 96 — `jvmArgumentProviders += testTask.jvmArgumentProviders`)
- `wasm/wasm.tests/build.gradle.kts` (lines 343, 355, 365, 376 — `jvmArgumentProviders += objects.newInstance<…>()`)

### C2. `.kt` convention sources — `+=` on a now-lazy `ListProperty`

Same surviving operator, but in plain `.kt` under a `kotlin-dsl` module the `org.gradle.kotlin.dsl`
`plusAssign` is on the classpath yet not auto-imported. If the form stops compiling against the preview API,
the correct fix is to add `import org.gradle.kotlin.dsl.*` (not to rewrite to `.add`). Deferred to task 07,
which sees whether the import is already present.

- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/setupIrJsBoxTests.kt` (line 50)
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/jsTest.kt` (line 39)

### C3. Integration-test fixture build scripts and embedded build-script strings (not part of this build)

These are inputs to KGP TestKit integration tests (sandboxed projects run against their own Gradle),
or build-script text inside Kotlin string literals in test sources — not configuration of this repo, and
the `excludes` receivers are the Android Gradle plugin's `PackagingOptions`, not `JacocoTaskExtension`.
Rewriting them would corrupt the fixtures.

- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/Kotlin2JsGradlePluginIT.kt` (lines 98, 371 — `args += [...]` inside a `"""…"""` build-script template)
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/android/KaptAndroidIT.kt` (line 101 — `arguments += [...]` inside an embedded Groovy build-script string)
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/AndroidSimpleComposeApp/build.gradle.kts` (line 44 — Android `packagingOptions … excludes +=`)
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/JBComposeApp/composeApp/build.gradle.kts` (line 56 — Android `packagingOptions … excludes +=`)
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/kapt2/android-databinding/app/build.gradle` (line 34 — Android `packagingOptions … excludes +=`)
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/kapt2/android-databinding/library/build.gradle` (line 31 — Android `packagingOptions … excludes +=`)
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/kapt2/jpms-module/build.gradle` (line 34 — `options.compilerArgs += [...]` in a fixture)

## D. Category D — `prop = value` assignments — survive via the Kotlin DSL assign overload

Every Cat-D hit is an assignment to a lazy property (`scalar`/`list`/`other`/`file_collection`). The
Kotlin DSL assign overload (compiler-plugin `assign`, in scope in `.gradle.kts` and via
`org.gradle.kotlin.dsl` in `.kt`) keeps `prop = value` compiling against the migrated types, so these are
left unchanged (rewriting to `.set(..)` would be cosmetic churn). Where a `.kt` convention/plugin source
lacks the import against the preview API, task 07 adds it. The only case that needs an argument wrap is
`DirectoryProperty`/`RegularFileProperty = String`, and none of these is that case (`url = … .toURI()`
already assigns a `URI`).

- `kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/ExecLlvm.kt` (line 19 — `executable = …`)
- `kotlin-native/performance/buildSrc/src/main/kotlin/RunKotlinNativeTask.kt` (lines 31, 145 — `standardOutput`/`executable`)
- `kotlin-native/performance/buildSrc/src/main/kotlin/SwiftBuildTask.kt` (line 81 — `standardOutput`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/exec.kt` (lines 39, 40 — `exec.standardOutput`/`exec.errorOutput`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/publishing/Publishing.kt` (line 152 — `artifactId =`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpackRunner.kt` (lines 107, 113, 131 — `standardOutput`/`errorOutput`/`args =`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/jvm/KotlinJvmBinariesDsl.kt` (lines 342, 345, 347, 348 — `classpath`/`applicationName`/`executableDir`/`defaultJvmOpts` on `CreateStartScripts`)
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/dependencyResolutionTests/MavenRepositories.kt` (line 26 — `it.url = … .toURI()`)
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/diagnosticsTests/AndroidPublicationNotConfiguredTest.kt` (lines 57, 58, 59 — `publication.groupId/artifactId/version =`)
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/utils/processes/ExecAsyncHandleTest.kt` (lines 64, 65, 91, 92, 146, 250 — `standardOutput`/`errorOutput`/`standardInput`/`executable =`)
- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/LibrariesCommon.kt` (line 57 — `classpath = objects.fileCollection().from()`)
- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/localDependencies.kt` (line 57 — `url = baseDir.toURI()`)
- `repo/gradle-build-conventions/gradle-plugins-common/src/main/kotlin/gradle/GradleCommon.kt` (line 893 — `classpath = classpath.filter { … }`)
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/ProjectTestsExtension.kt` (line 261 — `this.args = buildList { … }`)
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/generalTestTask.kt` (lines 113, 114, 277 — `classpath`/`testClassesDirs`/`maxParallelForks =` on `Test`)
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/testCodebaseTask.kt` (line 52 — `testClassesDirs =` on `Test`)

## E. Category E — collection ops with no lazy-property equivalent (deferred)

`.remove`/`.removeAll`/`.filterKeys` have no operator and no surviving form, so each is a real rewrite
*when the receiver is the migrated Gradle property* — but the receiver here is either an execution-time
context (mutating a finalized property in `doFirst`/`doLast` is not a simple `set(get() - …)`), a
read-then-filter that needs the value resolved with the right type, or a KGP-internal collection that the
compiler must confirm. All deferred to task 07/08, where the receiver type and the config-vs-execution
timing are known. (The three clearly config-time, receiver-confirmed cases were already rewritten — see
**Applied in task 06**.)

- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/compilerRunner/CompilerSystemPropertiesService.kt` (line 52 — `properties.remove(it)`; `properties` is a local map, likely not `WriteProperties.properties`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/kapt/Kapt3KotlinGradleSubplugin.kt` (line 371 — `options.compilerArgumentProviders.removeAll(...)`; receiver is the Android variant's `CompileOptions`-like object)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/ComputeLocalPackageDependencyInputFiles.kt` (line 85 — `exec.environment.remove(it)` inside an exec work action)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/FetchSyntheticImportProjectPackages.kt` (line 132 — `exec.environment.remove(key)`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt` (lines 155, 164 — `exec.environment.remove(it)`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/report/BuildReportsService.kt` (lines 376, 377 — `tags.remove(...)`; `tags` is a local `MutableList`, not `StandardJavadocDocletOptions.tags`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/tasks/KotlinNativeTest.kt` (line 97 — `environment.filterKeys(...)` read on `KotlinNativeTest`'s `environment`)
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/internal/compilerRunner/native/KotlinNativeToolRunner.kt` (line 121 — `spec.environment.remove(it)`)
- `native/native.tests/klib-compatibility/build.gradle.kts` (lines 139, 140 — `systemProperties.remove(...)` inside `doLast { }`, an execution-time mutation on a `Test`)
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/generalTestTask.kt` (line 258 — `filter.excludePatterns.removeAll(...)` inside `doFirst { }`, execution-time on a `Test` `SetProperty`)
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/nativeTest.kt` (line 451 — `systemProperties.filterKeys { … }` read on a `Test`'s `systemProperties`)
- `repo/gradle-build-conventions/test-data-manager-convention/src/main/kotlin/test-data-manager.gradle.kts` (line 113 — `testTask.systemProperties.filterKeys { … }` read; LHS `systemProperties =` survives via assign)
