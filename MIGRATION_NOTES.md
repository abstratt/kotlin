# Migration Notes

Curated analysis of the deferrals produced by `apply_migrations.py` for distro pair
`g951-to-PAPI-20260609`. The tool's boilerplate "out of scope" / "unconfirmed receiver"
reason strings have been replaced with per-site analysis.

## Real migration sites (already applied in this commit)

The only deferred entries that were genuine Gradle-property mutations were Category-C
`+=` operators on the now-lazy `jvmArgumentProviders` (`ListProperty`) and
`TestFilter.excludePatterns` (`SetProperty`). They were rewritten to `.add(...)` / `.addAll(...)`
and removed from this file:

- `libraries/kotlin.test/build.gradle.kts:331` — `filter.excludePatterns += "*ContributorTest"` -> `.add(...)` (Test.filter -> `TestFilter`, set)
- `repo/gradle-build-conventions/java-flight-recorder/src/main/kotlin/java-flight-recorder.gradle.kts:19` — `testTask.jvmArgumentProviders += …` -> `.add(…)` (Test -> `JavaForkOptions`, list)
- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/share-foreign-java-nullability-annotations.gradle.kts:29` — `jvmArgumentProviders += …` -> `.add(…)` (Test, list)
- `repo/gradle-build-conventions/test-data-manager-convention/src/main/kotlin/test-data-manager.gradle.kts:96` — `jvmArgumentProviders += testTask.jvmArgumentProviders` -> `.addAll(…)` (both sides now `ListProperty`)
- `wasm/wasm.tests/build.gradle.kts:343,355,365,376` — `jvmArgumentProviders += …` -> `.add(…)` (Test extension funcs, list)

Everything below is a **confirmed false positive** (the scanner matched on a generic method
name whose receiver is not the migrated Gradle type) or an **out-of-scope integration-test
fixture project**. None require changes.

## False positives — generic method name, non-Gradle receiver

### `getFile()` is a custom `Provider<RegularFile|Directory>` extension, not `PublicationArtifact.getFile()` (128 hits)

Defined in `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/utils/fileUtils.kt:123,126` as
`internal fun Provider<RegularFile>.getFile(): File = get().asFile` (and the `Provider<Directory>` overload).
Every call resolves to this extension on a `Provider`/`Property`, never to `org.gradle.api.publish.PublicationArtifact.getFile()`.

- `…/gradle/plugin/mpp/KotlinLLDBScript.kt` — lines 51,52
- `…/gradle/plugin/mpp/apple/AppleXcodeTasks.kt` — lines 599,602,606,607,608
- `…/gradle/plugin/mpp/apple/CheckXcodeTargetsConfigurationTask.kt` — lines 200,220,236,260
- `…/gradle/plugin/mpp/apple/XCFrameworkTask.kt` — line 290
- `…/gradle/plugin/mpp/apple/XcodeVersionTask.kt` — lines 50,103
- `…/gradle/plugin/mpp/apple/swiftexport/SwiftExport.kt` — lines 114,191,321
- `…/gradle/plugin/mpp/apple/swiftexport/internal/SwiftExportAction.kt` — lines 60,78
- `…/gradle/plugin/mpp/apple/swiftexport/tasks/BuildSPMSwiftExportPackage.kt` — lines 95,106,108,129,165
- `…/gradle/plugin/mpp/apple/swiftexport/tasks/GenerateSPMPackageFromSwiftExport.kt` — lines 67,79,88,100,132,145
- `…/gradle/plugin/mpp/apple/swiftexport/tasks/MergeStaticLibrariesTask.kt` — line 42
- `…/gradle/plugin/mpp/apple/swiftexport/tasks/SwiftExportTask.kt` — line 81
- `…/gradle/plugin/mpp/apple/swiftimport/ComputeLocalPackageDependencyInputFiles.kt` — line 57
- `…/gradle/plugin/mpp/apple/swiftimport/SwiftImportSetupAction.kt` — line 809
- `…/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt` — lines 56,57,91,111,117,134
- `…/gradle/plugin/mpp/apple/swiftimport/xcodeIntegrations.kt` — lines 127,229
- `…/gradle/plugin/mpp/uklibs/publication/ArchiveUklibTask.kt` — lines 72,73,79,80
- `…/gradle/targets/js/AbstractSetupTask.kt` — lines 122,123
- `…/gradle/targets/js/nodejs/NodeJsExec.kt` — line 89
- `…/gradle/targets/js/nodejs/NodeJsSetupTask.kt` — line 38
- `…/gradle/targets/js/npm/Npm.kt` — lines 28,138
- `…/gradle/targets/js/npm/NpmProject.kt` — line 129
- `…/gradle/targets/js/npm/PublicPackageJsonTask.kt` — line 79
- `…/gradle/targets/js/npm/resolver/KotlinCompilationNpmResolution.kt` — line 150
- `…/gradle/targets/js/npm/tasks/KotlinToolingSetupTask.kt` — lines 65,73
- `…/gradle/targets/js/swc/SwcEnvSpec.kt` — line 33
- `…/gradle/targets/js/swc/SwcSetupTask.kt` — line 40
- `…/gradle/targets/js/testing/KotlinWasmNode.kt` — line 58
- `…/gradle/targets/js/testing/WebpackBundleKotlinJsTests.kt` — line 101
- `…/gradle/targets/js/testing/karma/KotlinKarma.kt` — lines 389,396,400,409,422,423,429
- `…/gradle/targets/js/testing/mocha/KotlinMocha.kt` — lines 97,101
- `…/gradle/targets/js/typescript/TypeScriptValidationTask.kt` — line 99
- `…/gradle/targets/js/webpack/KotlinWebpack.kt` — line 290
- `…/gradle/targets/js/yarn/YarnSetupTask.kt` — line 37
- `…/gradle/targets/js/yarn/YarnWorkspaces.kt` — lines 28,97
- `…/gradle/targets/native/DefaultCInteropSettings.kt` — line 97
- `…/gradle/targets/native/cocoapods/CocoapodsExtension.kt` — line 131
- `…/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt` — lines 362,610
- `…/gradle/targets/native/cocoapods/tasks/DefFileTask.kt` — lines 37,41
- `…/gradle/targets/native/cocoapods/tasks/DummyFrameworkTask.kt` — lines 69,100,109,126,150
- `…/gradle/targets/native/cocoapods/tasks/PodBuildTask.kt` — line 92
- `…/gradle/targets/native/cocoapods/tasks/PodSetupBuildTask.kt` — line 57
- `…/gradle/targets/native/cocoapods/tasks/PodspecTask.kt` — line 130
- `…/gradle/targets/native/tasks/FatFrameworkTask.kt` — line 183
- `…/gradle/targets/native/tasks/KotlinNativeTasks.kt` — line 1004
- `…/gradle/targets/wasm/binaryen/BinaryenEnvSpec.kt` — line 36
- `…/gradle/targets/wasm/binaryen/BinaryenExec.kt` — line 128
- `…/gradle/targets/wasm/binaryen/BinaryenSetupTask.kt` — line 45
- `…/gradle/targets/wasm/binaryen/BinaryenWorkAction.kt` — lines 33,35,37
- `…/gradle/targets/wasm/d8/D8EnvSpec.kt` — line 57
- `…/gradle/targets/wasm/d8/D8SetupTask.kt` — line 42
- `…/gradle/targets/wasm/internal/WasmBinaryTransform.kt` — line 200
- `…/gradle/targets/wasm/nodejs/WasmNodeJsRootPlugin.kt` — line 129
- `…/gradle/targets/wasm/nodejs/WasmNpmTooling.kt` — lines 47,49
- `…/gradle/targets/web/nodejs/BaseNodeJsEnvSpec.kt` — line 44
- `…/gradle/targets/web/nodejs/NodeJsRootPluginApplier.kt` — line 196
- `…/gradle/targets/web/yarn/BaseYarnRootEnvSpec.kt` — line 72
- `…/gradle/tasks/Kotlin2JsCompile.kt` — lines 211,351
- `…/gradle/tasks/KotlinCompile.kt` — line 419
- `…/gradle/tasks/TasksOutputsBackup.kt` — line 99
- `…/gradle/utils/fileUtils.kt` — lines 123,126 (the extension declarations themselves)
- `…/functionalTest/…/unitTests/EmbedAndSignTaskTests.kt` — lines 53,82,86,90,91,113,121,154,158,234,259
- `…/functionalTest/…/unitTests/utils/ApplyEmbedAndSignEnvironment.kt` — lines 16,17
- `…/functionalTest/…/util/buildProject.kt` — line 192

### `getName()` overrides of `org.gradle.api.Named` / unrelated custom types, not `IvyArtifact.name` (75 hits)

`override fun getName(): String` implementations of `org.gradle.api.Named` (whose `getName()` is **not**
lazy-migrated), enum/attribute `getName()`, and plain custom `getName()` (e.g. `KotlinWebpackRule`,
`NpmDependency`, `ModuleVersionIdentifier`, native binary/target names). All return `String`; none is `IvyArtifact`.

- `kotlin-native/build-tools/…/bitcode/CompileToBitcodePlugin.kt` — lines 183,433
- `kotlin-native/build-tools/…/konan/tasks/KonanCompileTask.kt` — line 52
- `kotlin-native/build-tools/…/konan/target/TargetWithSanitizer.kt` — line 24
- `kotlin-native/performance/buildSrc/…/benchmark/SwiftBenchmarkingPlugin.kt` — line 63
- `libraries/reflect/build.gradle.kts` — line 115 (`getName()` on a custom transformer)
- `…/kotlin-compose-compiler/…/ComposeFeatureFlags.kt` — lines 27,38
- `…/kotlin-gradle-plugin-api/…/plugin/KotlinCompilation.kt` — line 318
- `…/kotlin-gradle-plugin-api/…/plugin/KotlinPlatformType.kt` — line 69
- `…/kotlin-gradle-plugin-api/…/plugin/KotlinTarget.kt` — line 163
- `…/kotlin-gradle-plugin-api/…/plugin/mpp/NativeBinaryTypes.kt` — line 45
- `…/gradle/dsl/KotlinNativeBinaryContainer.kt` — lines 54,149,152,164
- `…/gradle/plugin/mpp/KotlinSoftwareComponent.kt` — lines 46,191
- `…/gradle/plugin/mpp/KotlinTargetSoftwareComponentImpl.kt` — line 172
- `…/gradle/plugin/mpp/apple/AppleXcodeTasks.kt` — line 70
- `…/gradle/plugin/mpp/apple/XCFrameworkTask.kt` — lines 149,216,294,461,495
- `…/gradle/plugin/mpp/apple/swiftexport/SwiftExport.kt` — line 53
- `…/gradle/plugin/mpp/apple/swiftexport/internal/SwiftExportedDependency.kt` — lines 35,45
- `…/gradle/plugin/mpp/external/ExternalKotlinTargetComponent.kt` — line 51
- `…/gradle/plugin/mpp/external/ExternalKotlinTargetSoftwareComponent.kt` — line 59
- `…/gradle/plugin/mpp/kotlinVariants.kt` — lines 33,38,80,116
- `…/gradle/plugin/sources/DefaultKotlinSourceSet.kt` — line 71
- `…/gradle/targets/js/KotlinJsCompilerAttribute.kt` — lines 19,23
- `…/gradle/targets/js/KotlinWasmCompilerAttribute.kt` — lines 18,22
- `…/gradle/targets/js/ir/KotlinJsBrowserTestImpl.kt` — line 35
- `…/gradle/targets/js/ir/KotlinJsIrSubTarget.kt` — line 42
- `…/gradle/targets/js/npm/NpmDependency.kt` — line 36
- `…/gradle/targets/js/webpack/KotlinWebpackRule.kt` — lines 66,148,154,156
- `…/gradle/targets/native/DefaultCInteropSettings.kt` — line 66
- `…/gradle/targets/native/NativeBinaries.kt` — line 151
- `…/gradle/targets/native/cocoapods/CocoapodsExtension.kt` — lines 301,368
- `…/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt` — lines 68,634,644,655,656,657,700
- `…/gradle/testing/KotlinAggregateExecutionSource.kt` — lines 33,65
- `…/functionalTest/…/unitTests/InvokeWhenCreatedTest.kt` — line 27
- `…/functionalTest/…/unitTests/ReportDataTest.kt` — line 154
- `…/functionalTest/…/unitTests/SwiftExportUnitTests.kt` — line 211
- `…/gradle811/…/diagnostics/ProblemsReporterG811.kt` — lines 70,78,85
- `…/gradle88/…/diagnostics/ProblemsReporterG88.kt` — lines 70,78,85
- `repo/gradle-build-conventions/binary-compatibility-extended/…/targets/BcvTarget.kt` — line 73
- `repo/gradle-build-conventions/buildsrc-compat/…/KotlinModuleMetadataVersionBasedSkippingTransformer.kt` — line 43
- `repo/gradle-build-conventions/buildsrc-compat/…/plugins/CustomVariantPublishingDsl.kt` — lines 184,192,209

### `isEnabled(...)` on `HostManager` / `Logger` / `Kapt3GradleSubplugin`, not `BuildCache.enabled` (15 hits)

`HostManager().isEnabled(konanTarget)`, `logger.isEnabled(LogLevel)`, and
`Kapt3GradleSubplugin.isEnabled(project)` — none is the boolean property `BuildCache.enabled`
or `JacocoTaskExtension.enabled`. (Three are in cinterop/commonize test-fixture projects.)

- `kotlin-native/build-tools/…/dependencies/NativeDependenciesDownloader.kt` — line 61 (`dependencyProcessor.showInfo = logger.isEnabled(…)`)
- `…/integration-tests/src/test/kotlin/…/abi/AbiValidationKmpIT.kt` — line 205
- `…/integration-tests/src/test/resources/testProject/cinterop-MetadataDependencyTransformation-kt-50952/p1/build.gradle.kts` — line 23 (fixture)
- `…/integration-tests/src/test/resources/testProject/cinterop-MetadataDependencyTransformation-kt-50952/p2/build.gradle.kts` — line 20 (fixture)
- `…/integration-tests/src/test/resources/testProject/commonize-kt-50847-cinterop-missing-in-supported-target/build.gradle.kts` — line 20 (fixture)
- `…/gradle/internal/kapt/Kapt3KotlinGradleSubplugin.kt` — line 531
- `…/gradle/plugin/statistics/FusMetrics.kt` — line 416
- `…/gradle/targets/android/AndroidProjectHandler.kt` — line 256
- `…/gradle/targets/native/KotlinNativeTarget.kt` — line 48
- `…/gradle/targets/native/KotlinNativeTargetPreset.kt` — lines 135,159
- `…/gradle/targets/native/internal/PlatformLibrariesGenerator.kt` — line 185
- `…/gradle-plugin/src/test/kotlin/…/statistics/TestLogger.kt` — line 59 (`override fun isEnabled(level: LogLevel?)`)
- `…/gradle-plugin/src/test/kotlin/…/testhelpers/StubLogger.kt` — line 287 (`override fun isEnabled(level: LogLevel?)`)
- `native/kotlin-test-native-xctest/build.gradle.kts` — line 102 (`hostManager.isEnabled(target.konanTarget)`)

### `getDisplayName()` overrides on test descriptors / `ValueSource` / diagnostics, not `PluginDeclaration.displayName` (8 hits)

`override fun getDisplayName()` on `TestDescriptor`-like types, a `ValueSource` parameters impl,
and diagnostics groups. None is `org.gradle.plugin.devel.PluginDeclaration`.

- `…/gradle/internal/testing/TCServiceMessagesClient.kt` — line 450
- `…/gradle/plugin/internal/CustomPropertiesFileValueSource.kt` — line 39
- `…/gradle/targets/jvm/tasks/KotlinJvmTest.kt` — line 44
- `…/functionalTest/…/unitTests/ReportDataTest.kt` — lines 152,155
- `…/gradle811/…/diagnostics/ProblemsReporterG811.kt` — line 71
- `…/gradle88/…/diagnostics/ProblemsReporterG88.kt` — line 71
- `repo/kotlin-build-helpers/src/localProperties.kt` — line 26

### `getPath()` overrides on custom JS/WASM test-framework stubs, not `EarModule.path` (5 hits)

`override fun getPath(): String` returning synthetic test paths (e.g. `"$testPath:kotlinKarma"`).
None is `org.gradle.plugins.ear.descriptor.EarModule`.

- `…/gradle/targets/js/npm/RequiresNpmDependenciesTask.kt` — line 28
- `…/gradle/targets/js/testing/KotlinWasmD8.kt` — line 80
- `…/gradle/targets/js/testing/KotlinWasmNode.kt` — line 94
- `…/gradle/targets/js/testing/karma/KotlinKarma.kt` — line 107
- `…/gradle/targets/js/testing/mocha/KotlinMocha.kt` — line 71

### `getTags()` on the KGP `StatisticData`/report model, not `StandardJavadocDocletOptions.tags` (4 hits)

`data.getTags()` / `statisticData.getTags()` return KGP's own `StatTag` collection.

- `…/gradle/report/BuildReportsService.kt` — line 242
- `…/functionalTest/…/unitTests/ReportDataTest.kt` — lines 47,48,49

### `getDistributionType()` on KGP `NativeDistributionTypeProvider`, not `Wrapper.distributionType` (3 hits)

`NativeDistributionTypeProvider(...).getDistributionType()` returns KGP's native-distribution enum.

- `…/gradle/targets/native/NativeCompilerDownloader.kt` — lines 90,278
- `…/gradle/targets/native/toolchain/KotlinNativeBundleBuildService.kt` — line 154

### `getExcludes()` / `getIncludes()` overrides returning `MutableSet<String>`, not `JacocoTaskExtension` (4 hits)

`override fun getExcludes()/getIncludes()` on KGP compile-tool configs (backed by KGP `sourceFileFilter`),
not `org.gradle.testing.jacoco.plugins.JacocoTaskExtension`.

- `…/kotlin-gradle-plugin-api/…/tasks/KotlinTaskConfigs.kt` — lines 76 (excludes), 84 (includes)
- `…/gradle/tasks/AbstractKotlinCompileTool.kt` — lines 76 (includes), 79 (excludes)

### `getVersion()` / `getModule()` overrides on `ModuleVersionIdentifier` / `NpmDependency`, not Maven/Ivy publication (3 hits)

`kotlinVariants.kt:34` overrides `org.gradle.api.artifacts.ModuleVersionIdentifier.getVersion()` (a read-only
`String` accessor, not migrated); `:36` overrides `ModuleIdentifier.getModule()`. `NpmDependency.kt:38` is a
plain custom `getVersion()`. The scanner reports `kotlinVariants.kt:34` as `[CONFIRMED: MavenPublication]`
only because the file imports `MavenPublication` elsewhere — the receiver here is `ModuleVersionIdentifier`.

- `…/gradle/plugin/mpp/kotlinVariants.kt` — line 34 (`ModuleVersionIdentifier.getVersion`), line 36 (`ModuleIdentifier.getModule`)
- `…/gradle/targets/js/npm/NpmDependency.kt` — line 38 (custom `getVersion`)

### `System.getProperties()` (JDK), not `WriteProperties.properties` (1 hit)

- `…/internal/compilerRunner/native/KotlinNativeToolRunner.kt` — line 75 (`val systemProperties = System.getProperties()`)

### `args += listOf(...)` on `KotlinNpmInstallTask.args` (KGP `MutableList<String>`), not `ExecSpec.args` (1 hit)

`KotlinNpmInstallTask.args` is declared `val args: MutableList<String> = mutableListOf()`; `+=` is a plain
Kotlin list mutation, unrelated to `org.gradle.process.ExecSpec.args`.

- `build.gradle.kts` — line 849

## Out-of-scope integration-test fixture projects

These `.gradle`/`.gradle.kts` files under `kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/`
are standalone fixture builds copied to temp dirs and executed by integration tests against their own
Gradle/AGP versions. They are **not** configured by this repository's build (not reached by `help`/`assemble`),
and rewriting them would break those tests under the Gradle/AGP versions they target.

### Android `packaging { resources { excludes += … } }` — AGP `excludes`, not `JacocoTaskExtension.excludes` (4 hits)

- `…/testProject/AndroidSimpleComposeApp/build.gradle.kts` — line 44
- `…/testProject/JBComposeApp/composeApp/build.gradle.kts` — line 56
- `…/testProject/kapt2/android-databinding/app/build.gradle` — line 34
- `…/testProject/kapt2/android-databinding/library/build.gradle` — line 31

### `options.compilerArgs += [...]` inside a fixture's `compileJava.doFirst` (1 hit)

Gradle `CompileOptions.compilerArgs`, but in the `jpms-module` fixture project — left as-is so the fixture
keeps working under the Gradle version its integration test runs.

- `…/testProject/kapt2/jpms-module/build.gradle` — line 34
