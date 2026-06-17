# Migration Notes

Residual `scan_usages.py` hits after task 06, grouped by root cause. Each group is a curated false-positive analysis or an explicit defer-to-compile (tasks 07/08). The only data-driven rewrites this migration required have already been applied: the removed `JavaExec.setArgs/setClasspath` call sites in `KotlinJvmRun.kt` and the removed `ExecSpec.ignoreExitValue` site in `updateDefFileDependencies.kt`.

## Cat-B `getFile()` — custom KGP extension, not `PublicationArtifact.getFile()`

These call the project's own `internal fun Provider<RegularFile>.getFile(): File` / `Provider<Directory>.getFile(): File` extensions in `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/utils/fileUtils.kt` (they `return get().asFile`). The receiver is a `Provider<FileSystemLocation>`, never `org.gradle.api.publish.PublicationArtifact`. No change.

- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/KotlinLLDBScript.kt` line 51 [Cat-B]: `.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/KotlinLLDBScript.kt` line 52 [Cat-B]: `.writeText("command script import ${konanToolsDir.getFile().resolve("konan_lldb.py")}")`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/AppleXcodeTasks.kt` line 599 [Cat-B]: `internal val destinationFramework get() = destinationDirectory.getFile().resolve(sourceFramework.getFile()....`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/AppleXcodeTasks.kt` line 602 [Cat-B]: `internal val destinationDsym get() = destinationDirectory.getFile().resolve(sourceDsym.getFile().name)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/AppleXcodeTasks.kt` line 606 [Cat-B]: `copy(sourceFramework.getFile(), destinationFramework)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/AppleXcodeTasks.kt` line 607 [Cat-B]: `if (sourceDsym.isPresent && sourceDsym.getFile().exists()) {`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/AppleXcodeTasks.kt` line 608 [Cat-B]: `copy(sourceDsym.getFile(), destinationDsym)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/CheckXcodeTargetsConfigurationTask.kt` line 200 [Cat-B]: `val pbxprojContent = pbxprojJson.getFile().readText()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/CheckXcodeTargetsConfigurationTask.kt` line 220 [Cat-B]: `reportDiagnostic(KotlinToolingDiagnostics.NoApplicationTargetFoundDiagnostic(xcodeProjectPath.getFile()))`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/CheckXcodeTargetsConfigurationTask.kt` line 236 [Cat-B]: `KotlinToolingDiagnostics.MissingXcodeTargetDiagnostic(missingTargets, xcodeProjectPath.getFile())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/CheckXcodeTargetsConfigurationTask.kt` line 260 [Cat-B]: `"Failed to parse the JSON file for '${xcodeProjectPath.getFile().path}'. The file might be malformed.",`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XCFrameworkTask.kt` line 290 [Cat-B]: `get() = fatFrameworkDir(projectLayout.buildDirectory, xcFrameworkName.get(), buildType).getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XcodeVersionTask.kt` line 50 [Cat-B]: `val version = _xcodeVersion.getFile().readText()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XcodeVersionTask.kt` line 103 [Cat-B]: `outputFile.getFile().writeText(service.get().version.toString())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/SwiftExport.kt` line 114 [Cat-B]: `libraryName = mergeLibrariesTask.map { it.library.getFile().name },`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/SwiftExport.kt` line 191 [Cat-B]: `it.parameters.outputPath.getFile().parentFile`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/SwiftExport.kt` line 321 [Cat-B]: `task.addLibrary(packageBuildTask.map { it.packageLibrary.getFile() })`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/internal/SwiftExportAction.kt` line 60 [Cat-B]: `parameters.swiftModulesFile.getFile().writeText(json)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/internal/SwiftExportAction.kt` line 78 [Cat-B]: `outputPath = parameters.outputPath.getFile().toPath(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/BuildSPMSwiftExportPackage.kt` line 95 [Cat-B]: `private val packageRootPath get() = packageRoot.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/BuildSPMSwiftExportPackage.kt` line 106 [Cat-B]: `"TARGET_BUILD_DIR" to objectFilesPath.getFile().absolutePath,`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/BuildSPMSwiftExportPackage.kt` line 108 [Cat-B]: `"BUILT_PRODUCTS_DIR" to interfacesPath.getFile().absolutePath,`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/BuildSPMSwiftExportPackage.kt` line 129 [Cat-B]: `val derivedData = packageDerivedData.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/BuildSPMSwiftExportPackage.kt` line 165 [Cat-B]: `libraryTools.mergeLibraries(objectFilePaths, packageLibrary.getFile())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/GenerateSPMPackageFromSwiftExport.kt` line 67 [Cat-B]: `private val kotlinRuntimeModule get() = kotlinRuntime.getFile().name.split('_').joinToString(separator = ""...`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/GenerateSPMPackageFromSwiftExport.kt` line 79 [Cat-B]: `val modulesFile = swiftModulesFile.getFile().readText()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/GenerateSPMPackageFromSwiftExport.kt` line 88 [Cat-B]: `val swiftModulePath = sourcesPath.getFile().resolve(module.name).apply { createDirectory() }`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/GenerateSPMPackageFromSwiftExport.kt` line 100 [Cat-B]: `val bridgeModulePath = sourcesPath.getFile().resolve(module.bridgeName).apply { createDirectory() }`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/GenerateSPMPackageFromSwiftExport.kt` line 132 [Cat-B]: `val kotlinRuntimeModulePath = sourcesPath.getFile().resolve(kotlinRuntimeModule)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/GenerateSPMPackageFromSwiftExport.kt` line 145 [Cat-B]: `val manifest = packagePath.getFile().resolve("Package.swift")`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/MergeStaticLibrariesTask.kt` line 42 [Cat-B]: `val outputLib = library.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/tasks/SwiftExportTask.kt` line 81 [Cat-B]: `mainModuleInput.artifact.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/ComputeLocalPackageDependencyInputFiles.kt` line 57 [Cat-B]: `filesToTrackFromLocalPackages.getFile().writeText(`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/SwiftImportSetupAction.kt` line 809 [Cat-B]: `project.layout.buildDirectory.dir("tmp/swiftImport-unconfigured/$SYNTHETIC_IMPORT_TARGET_MAGIC_NAME").getFi...`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt` line 56 [Cat-B]: `val defFilesDir = parameters.defFilesOutputDir.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt` line 57 [Cat-B]: `val ldDumpDir = parameters.ldDumpOutputDir.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt` line 91 [Cat-B]: `val dumpIntermediates = parameters.clangDumpIntermediatesDir.getFile().also {`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt` line 111 [Cat-B]: `val projectRoot = parameters.syntheticImportProjectRoot.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt` line 117 [Cat-B]: `val dd = parameters.syntheticImportDd.getFile().resolve("dd_$sdk")`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt` line 134 [Cat-B]: `parameters.swiftPMDependenciesCheckout.getFile().path,`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/xcodeIntegrations.kt` line 127 [Cat-B]: `xcodeprojTemporaries.getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/xcodeIntegrations.kt` line 229 [Cat-B]: `xcodeprojTemporaries.getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/uklibs/publication/ArchiveUklibTask.kt` line 72 [Cat-B]: `outputZip.getFile().parentFile.mkdirs()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/uklibs/publication/ArchiveUklibTask.kt` line 73 [Cat-B]: `temporariesDirectory.getFile().mkdirs()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/uklibs/publication/ArchiveUklibTask.kt` line 79 [Cat-B]: `outputZip = outputZip.getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/uklibs/publication/ArchiveUklibTask.kt` line 80 [Cat-B]: `temporariesDirectory = temporariesDirectory.getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/AbstractSetupTask.kt` line 122 [Cat-B]: `destinationProvider.getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/AbstractSetupTask.kt` line 123 [Cat-B]: `destinationHashFileProvider.getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/nodejs/NodeJsExec.kt` line 89 [Cat-B]: `npmToolingEnvDir.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/nodejs/NodeJsSetupTask.kt` line 38 [Cat-B]: `val destination = destinationProvider.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/Npm.kt` line 28 [Cat-B]: `.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/Npm.kt` line 138 [Cat-B]: `val npmProjectWorkspaces = npmProjects.map { it.npmProjectDir.getFile().relativeTo(nodeJsWorldDir).invarian...`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/NpmProject.kt` line 129 [Cat-B]: `NpmProjectModules(dir.getFile())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/PublicPackageJsonTask.kt` line 79 [Cat-B]: `.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/resolver/KotlinCompilationNpmResolution.kt` line 150 [Cat-B]: `packageJson.saveTo(resolution.npmProjectDir.getFile().resolve(NpmProject.PACKAGE_JSON))`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/tasks/KotlinToolingSetupTask.kt` line 65 [Cat-B]: `val destinationDir = destination.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/tasks/KotlinToolingSetupTask.kt` line 73 [Cat-B]: `if (nodeModules.getFile().exists()) return // return from install`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/swc/SwcEnvSpec.kt` line 33 [Cat-B]: `val targetPath = installationDirectory.getFile().resolve(requiredVersionName)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/swc/SwcSetupTask.kt` line 40 [Cat-B]: `it.into(destinationProvider.getFile())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/KotlinWasmNode.kt` line 58 [Cat-B]: `workingDir = launchOpts.workingDir.getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/WebpackBundleKotlinJsTests.kt` line 101 [Cat-B]: `val npmToolingEnv = npmToolingEnvDir.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/karma/KotlinKarma.kt` line 389 [Cat-B]: `val modules = NpmProjectModules(npmToolingDir.getFile())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/karma/KotlinKarma.kt` line 396 [Cat-B]: `val karmaConfJs = npmProject.dir.getFile().resolve("karma.conf.js")`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/karma/KotlinKarma.kt` line 400 [Cat-B]: `task.inputFileProperty.getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/karma/KotlinKarma.kt` line 409 [Cat-B]: `npmProject.dir.getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/karma/KotlinKarma.kt` line 422 [Cat-B]: `npmProjectNodeModulesDir.getFile().normalize().absolutePath,`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/karma/KotlinKarma.kt` line 423 [Cat-B]: `npmToolingDir.getFile().resolve("node_modules").normalize().absolutePath`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/karma/KotlinKarma.kt` line 429 [Cat-B]: `npmToolingDir.getFile().resolve("node_modules").normalize().absolutePath`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/mocha/KotlinMocha.kt` line 97 [Cat-B]: `val modules = NpmProjectModules(npmProjectDir.getFile())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/mocha/KotlinMocha.kt` line 101 [Cat-B]: `val file = task.inputFileProperty.getFile().toString()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/typescript/TypeScriptValidationTask.kt` line 99 [Cat-B]: `val modules = NpmProjectModules(npmProjectDir.getFile())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpack.kt` line 290 [Cat-B]: `npmToolingEnvDir = npmToolingEnvDir.getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/yarn/YarnSetupTask.kt` line 37 [Cat-B]: `it.into(destinationProvider.getFile().parentFile)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/yarn/YarnWorkspaces.kt` line 28 [Cat-B]: `.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/yarn/YarnWorkspaces.kt` line 97 [Cat-B]: `val npmProjectWorkspaces = npmProjects.map { it.npmProjectDir.getFile().relativeTo(nodeJsWorldDir).path }`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/DefaultCInteropSettings.kt` line 97 [Cat-B]: `get() = definitionFile.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/CocoapodsExtension.kt` line 131 [Cat-B]: `var publishDir: File = CocoapodsBuildDirs(project.layout).publish.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt` line 362 [Cat-B]: `val podBuildSettings = PodBuildSettingsProperties.readSettingsFromFile(buildSettingsFileProvider.getFile())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt` line 610 [Cat-B]: `val podBuildSettings = PodBuildSettingsProperties.readSettingsFromFile(buildSettingsFileProvider.getFile())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/DefFileTask.kt` line 37 [Cat-B]: `get() = defFile.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/DefFileTask.kt` line 41 [Cat-B]: `val output = defFile.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/DummyFrameworkTask.kt` line 69 [Cat-B]: `get() = outputFramework.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/DummyFrameworkTask.kt` line 100 [Cat-B]: `outputFramework.getFile().resolve(relativeTo)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/DummyFrameworkTask.kt` line 109 [Cat-B]: `outputFramework.getFile().resolve(relativeTo),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/DummyFrameworkTask.kt` line 126 [Cat-B]: `with(outputFramework.getFile()) {`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/DummyFrameworkTask.kt` line 150 [Cat-B]: `val framework = outputFramework.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/PodBuildTask.kt` line 92 [Cat-B]: `val podBuildSettings = PodBuildSettingsProperties.readSettingsFromFile(buildSettingsFile.getFile())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/PodSetupBuildTask.kt` line 57 [Cat-B]: `buildSettingsFile.getFile().let { bsf ->`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/tasks/PodspecTask.kt` line 130 [Cat-B]: `val frameworkDir = projectLayout.cocoapodsBuildDirs.framework.getFile().relativeTo(outputFile.parentFile)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/tasks/FatFrameworkTask.kt` line 183 [Cat-B]: `get() = destinationDirProperty.file("$fatFrameworkName.framework").getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/tasks/KotlinNativeTasks.kt` line 1004 [Cat-B]: `addArgIfNotNull("-def", definitionFile.getFile().absolutePath)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenEnvSpec.kt` line 36 [Cat-B]: `val targetPath = installationDirectory.getFile().resolve(requiredVersionName)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenExec.kt` line 128 [Cat-B]: `it.outputFile.set(outputDirectory.file(inputFile.name).getFile())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenSetupTask.kt` line 45 [Cat-B]: `it.into(destinationProvider.getFile().parentFile)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenWorkAction.kt` line 33 [Cat-B]: `it.workingDir = parameters.workingDir.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenWorkAction.kt` line 35 [Cat-B]: `parameters.inputFile.getFile().absolutePath +`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenWorkAction.kt` line 37 [Cat-B]: `parameters.outputFile.getFile().absolutePath`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/d8/D8EnvSpec.kt` line 57 [Cat-B]: `val targetPath = installationDirectory.getFile().resolve(requiredVersionName)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/d8/D8SetupTask.kt` line 42 [Cat-B]: `it.into(destinationProvider.getFile())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/internal/WasmBinaryTransform.kt` line 200 [Cat-B]: `GradleCompilerRunner.getOrCreateSessionFlagFile(LOGGER, parameters.projectSessionsDir.getFile()),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/nodejs/WasmNodeJsRootPlugin.kt` line 129 [Cat-B]: `toolingInstall.nodeModules.getFile().exists()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/nodejs/WasmNpmTooling.kt` line 47 [Cat-B]: `installationDir.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/nodejs/WasmNpmTooling.kt` line 49 [Cat-B]: `defaultInstallationDir.map { it.dir(hashVersion) }.getFile()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/web/nodejs/BaseNodeJsEnvSpec.kt` line 44 [Cat-B]: `val nodeDir = installationDirectory.getFile().resolve(nodeDirName)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/web/nodejs/NodeJsRootPluginApplier.kt` line 196 [Cat-B]: `npmInstall.nodeModules.getFile().exists()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/web/yarn/BaseYarnRootEnvSpec.kt` line 72 [Cat-B]: `val home = installationDirectory.getFile().resolve("yarn-v${version.get()}")`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/Kotlin2JsCompile.kt` line 211 [Cat-B]: `args.sourceMapBaseDirs = sourceMapBaseDir.orElse(projectDirectory).getFile().absolutePath`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/Kotlin2JsCompile.kt` line 351 [Cat-B]: `buildDir = projectLayout.buildDirectory.getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/KotlinCompile.kt` line 419 [Cat-B]: `buildDir = projectLayout.buildDirectory.getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/TasksOutputsBackup.kt` line 99 [Cat-B]: `Files.walk(snapshotsDir.getFile().toPath())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/utils/fileUtils.kt` line 123 [Cat-B]: `internal fun Provider<RegularFile>.getFile(): File = get().asFile`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/utils/fileUtils.kt` line 126 [Cat-B]: `internal fun Provider<Directory>.getFile(): File = get().asFile`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/EmbedAndSignTaskTests.kt` line 53 [Cat-B]: `project.layout.buildDirectory.file("bin/iosSimulatorArm64/debugFramework/Foo.framework").getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/EmbedAndSignTaskTests.kt` line 82 [Cat-B]: `project.layout.buildDirectory.file("bin/iosSimulatorArm64/debugFramework/Foo.framework").getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/EmbedAndSignTaskTests.kt` line 86 [Cat-B]: `project.layout.buildDirectory.file("bin/iosX64/debugFramework/Foo.framework").getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/EmbedAndSignTaskTests.kt` line 90 [Cat-B]: `project.layout.buildDirectory.file("bin/iosSimulatorArm64/debugFramework/Foo.framework").getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/EmbedAndSignTaskTests.kt` line 91 [Cat-B]: `project.layout.buildDirectory.file("bin/iosX64/debugFramework/Foo.framework").getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/EmbedAndSignTaskTests.kt` line 113 [Cat-B]: `project.layout.buildDirectory.file("xcode-frameworks/Debug/iphonesimulator/Foo.framework").getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/EmbedAndSignTaskTests.kt` line 121 [Cat-B]: `project.layout.buildDirectory.file("xcode-frameworks/Debug/iphonesimulator/Foo.framework.dSYM").getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/EmbedAndSignTaskTests.kt` line 154 [Cat-B]: `project.layout.buildDirectory.file("xcode-frameworks/Debug/iphonesimulator/Foo.framework").getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/EmbedAndSignTaskTests.kt` line 158 [Cat-B]: `project.layout.buildDirectory.file("xcode-frameworks/Debug/iphonesimulator/Foo.framework.dSYM").getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/EmbedAndSignTaskTests.kt` line 234 [Cat-B]: `project.layout.buildDirectory.file("xcode-frameworks/Debug/iphonesimulator/Foo.framework.dSYM").getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/EmbedAndSignTaskTests.kt` line 259 [Cat-B]: `project.layout.buildDirectory.file("xcode-frameworks/Debug/iphonesimulator/Foo.framework.dSYM").getFile(),`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/utils/ApplyEmbedAndSignEnvironment.kt` line 16 [Cat-B]: `builtProductsDirectory: String = layout.buildDirectory.dir("products").getFile().absolutePath,`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/utils/ApplyEmbedAndSignEnvironment.kt` line 17 [Cat-B]: `targetBuildDirectory: String = layout.buildDirectory.dir("buildDir").getFile().absolutePath,`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/util/buildProject.kt` line 192 [Cat-B]: `project.layout.buildDirectory.getFile().apply {`

## Cat-B `getName/getVersion/getModule/getPath/getDisplayName/getDistributionType/getIncludes/getExcludes/getTags` — project's own types

All are `override fun get...()` declarations or calls on the project's own `Named`/component/domain types (e.g. `KotlinSoftwareComponent`, `NativeBuildType`, `NativeDistributionTypeProvider`, `KotlinTarget`, `RequiresNpmDependenciesTask`), implementing `org.gradle.api.Named` or project interfaces — not the flagged `IvyArtifact`/`MavenPublication`/`IvyPublication`/`StandardJavadocDocletOptions`/`JacocoTaskExtension` types (matched only via an unrelated import). No change.

- `kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/bitcode/CompileToBitcodePlugin.kt` line 183 [Cat-B]: `override fun getName() = name`
- `kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/bitcode/CompileToBitcodePlugin.kt` line 433 [Cat-B]: `override fun getName() = name`
- `kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/gradle/plugin/konan/tasks/KonanCompileTask.kt` line 52 [Cat-B]: `override fun getName() = _name`
- `kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/konan/target/TargetWithSanitizer.kt` line 24 [Cat-B]: `override fun getName(): String = "$target${sanitizer.targetSuffix}"`
- `kotlin-native/performance/buildSrc/src/main/kotlin/benchmark/SwiftBenchmarkingPlugin.kt` line 63 [Cat-B]: `val xcFrameworkTask = tasks.named("assemble${NATIVE_FRAMEWORK_NAME.capitalized}${project.buildType.getName(...`
- `libraries/reflect/build.gradle.kts` line 115 [Cat-B]: `override fun getName() = "KotlinModuleShadowTransformer"`
- `libraries/tools/kotlin-compose-compiler/src/common/kotlin/org/jetbrains/kotlin/compose/compiler/gradle/ComposeFeatureFlags.kt` line 27 [Cat-B]: `override fun getName(): String = feature.name`
- `libraries/tools/kotlin-compose-compiler/src/common/kotlin/org/jetbrains/kotlin/compose/compiler/gradle/ComposeFeatureFlags.kt` line 38 [Cat-B]: `override fun getName(): String = "Disabled ${feature.name}"`
- `libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/KotlinCompilation.kt` line 318 [Cat-B]: `override fun getName(): String = compilationName`
- `libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/KotlinPlatformType.kt` line 69 [Cat-B]: `override fun getName(): String = name`
- `libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/KotlinTarget.kt` line 163 [Cat-B]: `override fun getName(): String = targetName`
- `libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/NativeBinaryTypes.kt` line 45 [Cat-B]: `override fun getName(): String = name.lowercase()`
- `libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/KotlinTaskConfigs.kt` line 76 [Cat-B]: `override fun getExcludes(): MutableSet<String>`
- `libraries/tools/kotlin-gradle-plugin-api/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/KotlinTaskConfigs.kt` line 84 [Cat-B]: `override fun getIncludes(): MutableSet<String>`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/dsl/KotlinNativeBinaryContainer.kt` line 54 [Cat-B]: `"Expected: ${buildType.getName()} $classifier. Actual: ${binary.buildType.getName()} ${binary.outputKind.ta...`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/dsl/KotlinNativeBinaryContainer.kt` line 149 [Cat-B]: `lowerCamelCaseName(prefix, buildType.getName(), outputKindClassifier)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/dsl/KotlinNativeBinaryContainer.kt` line 152 [Cat-B]: `val suffix = lowerCamelCaseName(buildType.getName(), outputKindClassifier)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/dsl/KotlinNativeBinaryContainer.kt` line 164 [Cat-B]: `override fun getName(): String = name`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/testing/TCServiceMessagesClient.kt` line 450 [Cat-B]: `override fun getDisplayName(): String = fullNameWithoutRoot`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/internal/CustomPropertiesFileValueSource.kt` line 39 [Cat-B]: `override fun getDisplayName(): String = "properties file ${parameters.propertiesFile.get().asFile.absoluteP...`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/KotlinSoftwareComponent.kt` line 46 [Cat-B]: `override fun getName(): String = name`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/KotlinSoftwareComponent.kt` line 191 [Cat-B]: `override fun getName(): String = dependencyConfigurationName`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/KotlinTargetSoftwareComponentImpl.kt` line 172 [Cat-B]: `override fun getName(): String = adhocComponent.name`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/AppleXcodeTasks.kt` line 70 [Cat-B]: `frameworkBuildType.getName(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XCFrameworkTask.kt` line 149 [Cat-B]: `val xcframeworkVariant = lowerCamelCaseName(xcFrameworkName, buildType.getName())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XCFrameworkTask.kt` line 216 [Cat-B]: `buildType.getName(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XCFrameworkTask.kt` line 294 [Cat-B]: `get() = outputDir.resolve(buildType.getName()).resolve("${xcFrameworkName.get()}.xcframework")`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XCFrameworkTask.kt` line 461 [Cat-B]: `.resolve(buildType.getName())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/XCFrameworkTask.kt` line 495 [Cat-B]: `.dir(buildType.getName())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/SwiftExport.kt` line 53 [Cat-B]: `buildType.getName(),`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/internal/SwiftExportedDependency.kt` line 35 [Cat-B]: `override fun getName(): String = coordinates.let { "${it.group}:${it.name}:${it.version}" }`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftexport/internal/SwiftExportedDependency.kt` line 45 [Cat-B]: `override fun getName(): String = projectPath`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/external/ExternalKotlinTargetComponent.kt` line 51 [Cat-B]: `override fun getName(): String = target.name`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/external/ExternalKotlinTargetSoftwareComponent.kt` line 59 [Cat-B]: `override fun getName(): String = adhocSoftwareComponent.name`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/kotlinVariants.kt` line 33 [Cat-B]: `override fun getName() = moduleCoordinates.name`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/kotlinVariants.kt` line 34 [Cat-B]: `override fun getVersion() = moduleCoordinates.version ?: UNSPECIFIED_GAV_FIELD`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/kotlinVariants.kt` line 36 [Cat-B]: `override fun getModule(): ModuleIdentifier = object : ModuleIdentifier {`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/kotlinVariants.kt` line 38 [Cat-B]: `override fun getName(): String = moduleCoordinates.name`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/kotlinVariants.kt` line 80 [Cat-B]: `override fun getName(): String = componentName ?: producingCompilation.target.targetName`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/kotlinVariants.kt` line 116 [Cat-B]: `override fun getName(): String = lowerCamelCaseName(target.targetName, *flavorNames.toTypedArray())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/sources/DefaultKotlinSourceSet.kt` line 71 [Cat-B]: `override fun getName(): String = displayName`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/report/BuildReportsService.kt` line 242 [Cat-B]: `tags.addAll(data.getTags())`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/KotlinJsCompilerAttribute.kt` line 19 [Cat-B]: `override fun getName(): String =`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/KotlinJsCompilerAttribute.kt` line 23 [Cat-B]: `getName()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/KotlinWasmCompilerAttribute.kt` line 18 [Cat-B]: `override fun getName(): String =`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/KotlinWasmCompilerAttribute.kt` line 22 [Cat-B]: `getName()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/ir/KotlinJsBrowserTestImpl.kt` line 35 [Cat-B]: `override fun getName(): String = name`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/ir/KotlinJsIrSubTarget.kt` line 42 [Cat-B]: `override fun getName(): String = disambiguationClassifier`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/NpmDependency.kt` line 36 [Cat-B]: `override fun getName() = name`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/NpmDependency.kt` line 38 [Cat-B]: `override fun getVersion() = version`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/RequiresNpmDependenciesTask.kt` line 28 [Cat-B]: `override fun getPath(): String`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/KotlinWasmD8.kt` line 80 [Cat-B]: `override fun getPath(): String = "$testPath:kotlinTestFrameworkStub"`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/KotlinWasmNode.kt` line 94 [Cat-B]: `override fun getPath(): String = "$testPath:kotlinTestFrameworkStub"`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/karma/KotlinKarma.kt` line 107 [Cat-B]: `override fun getPath() = "$basePath:kotlinKarma"`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/mocha/KotlinMocha.kt` line 71 [Cat-B]: `override fun getPath() = "$basePath:kotlinMocha"`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpackRule.kt` line 66 [Cat-B]: `get() = (this::class.simpleName?.removeSuffix("_Decorated") ?: "KotlinWebpackRule") + "[${getName()}]"`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpackRule.kt` line 148 [Cat-B]: `override fun getName(): String = name`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpackRule.kt` line 154 [Cat-B]: `override fun equals(other: Any?): Boolean = other is KotlinWebpackRule && getName() == other.getName()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpackRule.kt` line 156 [Cat-B]: `override fun hashCode(): Int = getName().hashCode()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/jvm/tasks/KotlinJvmTest.kt` line 44 [Cat-B]: `override fun getDisplayName(): String = "${test.displayName}[$targetName]"`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/DefaultCInteropSettings.kt` line 66 [Cat-B]: `override fun getName(): String = params.name`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/NativeBinaries.kt` line 151 [Cat-B]: `override fun getName(): String = name`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/NativeCompilerDownloader.kt` line 90 [Cat-B]: `NativeDistributionTypeProvider(PropertiesProvider(project).nativeDistributionType).getDistributionType().su...`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/NativeCompilerDownloader.kt` line 278 [Cat-B]: `val distributionType = NativeDistributionTypeProvider(PropertiesProvider(project).nativeDistributionType).g...`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/CocoapodsExtension.kt` line 301 [Cat-B]: `override fun getName(): String = name`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/CocoapodsExtension.kt` line 368 [Cat-B]: `override fun getName(): String = name`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt` line 68 [Cat-B]: `return root.map { it.dir("fat-frameworks/${buildType.getName()}") }`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt` line 634 [Cat-B]: `registerTask(lowerCamelCaseName(POD_FRAMEWORK_PREFIX, "publish", buildType.getName(), "XCFramework")) { tas...`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt` line 644 [Cat-B]: `task.description = "Produces ${buildType.getName().capitalizeAsciiOnly()} XCFramework for all requested tar...`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt` line 655 [Cat-B]: `val task = project.registerTask<PodspecTask>(lowerCamelCaseName(POD_FRAMEWORK_PREFIX, "spec", buildType.get...`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt` line 656 [Cat-B]: `task.description = "Generates podspec for ${buildType.getName().capitalizeAsciiOnly()} XCFramework publishing"`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt` line 657 [Cat-B]: `task.outputDir.set(xcFrameworkTask.map { it.outputDir.resolve(it.buildType.getName()) })`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/cocoapods/KotlinCocoapodsPlugin.kt` line 700 [Cat-B]: `lowerCamelCaseName(POD_FRAMEWORK_PREFIX, buildType.getName(), appleTarget.targetName, "FatFramework")`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/toolchain/KotlinNativeBundleBuildService.kt` line 154 [Cat-B]: `val distributionType = NativeDistributionTypeProvider(nativeDistributionType).getDistributionType()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/AbstractKotlinCompileTool.kt` line 76 [Cat-B]: `final override fun getIncludes(): MutableSet<String> = sourceFileFilter.includes`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/AbstractKotlinCompileTool.kt` line 79 [Cat-B]: `final override fun getExcludes(): MutableSet<String> = sourceFileFilter.excludes`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/testing/KotlinAggregateExecutionSource.kt` line 33 [Cat-B]: `override fun getName(): String =`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/testing/KotlinAggregateExecutionSource.kt` line 65 [Cat-B]: `override fun getName() = testRunName`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/InvokeWhenCreatedTest.kt` line 27 [Cat-B]: `override fun getName(): String = name`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/ReportDataTest.kt` line 47 [Cat-B]: `assertTrue(statisticData.getTags().contains(StatTag.KOTLIN_DEBUG))`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/ReportDataTest.kt` line 48 [Cat-B]: `assertTrue(statisticData.getTags().contains(StatTag.NON_INCREMENTAL))`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/ReportDataTest.kt` line 49 [Cat-B]: `assertTrue(statisticData.getTags().contains(StatTag.KOTLIN_2))`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/ReportDataTest.kt` line 152 [Cat-B]: `override fun getDisplayName(): String = "some name"`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/ReportDataTest.kt` line 154 [Cat-B]: `override fun getName(): String = "task_name"`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/ReportDataTest.kt` line 155 [Cat-B]: `override fun getDisplayName(): String = "some name"`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/SwiftExportUnitTests.kt` line 211 [Cat-B]: `val buildTypeName = buildType.getName()`
- `libraries/tools/kotlin-gradle-plugin/src/gradle811/kotlin/org/jetbrains/kotlin/gradle/plugin/diagnostics/ProblemsReporterG811.kt` line 70 [Cat-B]: `override fun getName() = group.groupId.toLowerCaseAsciiOnly()`
- `libraries/tools/kotlin-gradle-plugin/src/gradle811/kotlin/org/jetbrains/kotlin/gradle/plugin/diagnostics/ProblemsReporterG811.kt` line 71 [Cat-B]: `override fun getDisplayName() = group.displayName`
- `libraries/tools/kotlin-gradle-plugin/src/gradle811/kotlin/org/jetbrains/kotlin/gradle/plugin/diagnostics/ProblemsReporterG811.kt` line 78 [Cat-B]: `if (getName() != other.name) return false`
- `libraries/tools/kotlin-gradle-plugin/src/gradle811/kotlin/org/jetbrains/kotlin/gradle/plugin/diagnostics/ProblemsReporterG811.kt` line 85 [Cat-B]: `var result = getName().hashCode()`
- `libraries/tools/kotlin-gradle-plugin/src/gradle88/kotlin/org/jetbrains/kotlin/gradle/plugin/diagnostics/ProblemsReporterG88.kt` line 70 [Cat-B]: `override fun getName() = group.groupId`
- `libraries/tools/kotlin-gradle-plugin/src/gradle88/kotlin/org/jetbrains/kotlin/gradle/plugin/diagnostics/ProblemsReporterG88.kt` line 71 [Cat-B]: `override fun getDisplayName() = group.displayName`
- `libraries/tools/kotlin-gradle-plugin/src/gradle88/kotlin/org/jetbrains/kotlin/gradle/plugin/diagnostics/ProblemsReporterG88.kt` line 78 [Cat-B]: `if (getName() != other.name) return false`
- `libraries/tools/kotlin-gradle-plugin/src/gradle88/kotlin/org/jetbrains/kotlin/gradle/plugin/diagnostics/ProblemsReporterG88.kt` line 85 [Cat-B]: `var result = getName().hashCode()`
- `repo/gradle-build-conventions/binary-compatibility-extended/src/main/kotlin/targets/BcvTarget.kt` line 73 [Cat-B]: `override fun getName(): String = platformType`
- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/KotlinModuleMetadataVersionBasedSkippingTransformer.kt` line 43 [Cat-B]: `override fun getName(): String = "Skips .kotlin_module files of a version >= $pivotVersionAsMetadataVersion"`
- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/plugins/CustomVariantPublishingDsl.kt` line 184 [Cat-B]: `override fun getName(): String = newName`
- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/plugins/CustomVariantPublishingDsl.kt` line 192 [Cat-B]: `override fun getName(): String = base.name`
- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/plugins/CustomVariantPublishingDsl.kt` line 209 [Cat-B]: `override fun getName(): String = mainComponent.name`
- `repo/kotlin-build-helpers/src/localProperties.kt` line 26 [Cat-B]: `override fun getDisplayName(): String = "properties file ${parameters.propertiesFile.get().asFile.absoluteP...`

## Cat-B `getProperties()` — `java.lang.System.getProperties()` (JDK)

`System.getProperties()` is the JDK API, not `org.gradle.api.tasks.WriteProperties.getProperties()`. No change.

- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/internal/compilerRunner/native/KotlinNativeToolRunner.kt` line 75 [Cat-B]: `val systemProperties = System.getProperties()`

## Cat-A `setUrl(...)` — `setUrl(Object)`/`setUrl(String)` survives the migration

javap of the preview distribution shows the `MavenArtifactRepository` family still declares `public abstract void setUrl(java.lang.Object)` / `setUrl(String)`; only `org.gradle.api.artifacts.repositories.UrlArtifactRepository.setUrl(java.net.URI)` was removed. Every site passes a `String`/`File`/`Object`, resolving to the surviving overload. No change (rewriting to `getUrl().set(String)` would not compile — `Property<URI>`).

- `build.gradle.kts` line 282 [Cat-A]: `maven { setUrl("https://www.jetbrains.com/intellij-repository/snapshots") }`
- `kotlin-native/build-tools/settings.gradle.kts` line 12 [Cat-A]: `mavenCentral { setUrl("https://cache-redirector.jetbrains.com/maven-central") }`
- `kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/CopySamples.kt` line 62 [Cat-A]: `"mavenCentral()" to "maven { setUrl(\"https://cache-redirector.jetbrains.com/maven-central\") }",`
- `kotlin-native/performance/buildSrc/settings.gradle.kts` line 7 [Cat-A]: `mavenCentral { setUrl("https://cache-redirector.jetbrains.com/maven-central") }`
- `kotlin-native/performance/buildSrc/settings.gradle.kts` line 15 [Cat-A]: `mavenCentral { setUrl("https://cache-redirector.jetbrains.com/maven-central") }`
- `kotlin-native/performance/settings.gradle.kts` line 11 [Cat-A]: `mavenCentral { setUrl("https://cache-redirector.jetbrains.com/maven-central") }`
- `kotlin-native/performance/settings.gradle.kts` line 38 [Cat-A]: `mavenCentral { setUrl("https://cache-redirector.jetbrains.com/maven-central") }`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/mpp/MppMetadataResolutionIT.kt` line 391 [Cat-A]: `it.setUrl(localRepoString)`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/mpp/MppMetadataResolutionIT.kt` line 448 [Cat-A]: `it.setUrl(localRepoString)`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/testbase/testProjectsBuildScriptInjectionDsl.kt` line 32 [Cat-A]: `if (localRepoDir != null) maven.setUrl(localRepoDir)`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/testbase/testProjectsBuildScriptInjectionDsl.kt` line 33 [Cat-A]: `else maven.setUrl(project.layout.projectDirectory.dir("repo"))`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/testbase/xcodeTestHelpers.kt` line 170 [Cat-A]: `file.modify { it.replace("mavenLocal()", "maven { setUrl(\"$mavenLocalOverride\") }") }`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/differentClassloaders/jvm-app/build.gradle` line 35 [Cat-A]: `maven { setUrl("${rootProject.buildDir}/repo") }`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/differentClassloaders/mpp-lib/build.gradle` line 22 [Cat-A]: `maven { setUrl("${rootProject.buildDir}/repo") }`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/native-apple-devices-common/common-ios/lib/build.gradle.kts` line 37 [Cat-A]: `maven { setUrl("<localRepo>") }`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/native-apple-devices-common/common-tvos/lib/build.gradle.kts` line 37 [Cat-A]: `maven { setUrl("<localRepo>") }`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/native-apple-devices-common/common-watchos/lib/build.gradle.kts` line 49 [Cat-A]: `maven { setUrl("<localRepo>") }`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/NativeCompilerDownloader.kt` line 134 [Cat-A]: `repo.setUrl(repoUrl)`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/dependencyResolutionTests/MavenRepositories.kt` line 15 [Cat-A]: `maven { it.setUrl("https://cache-redirector.jetbrains.com/maven-central") }`
- `repo/gradle-build-conventions/gradle-plugins-common/src/main/kotlin/plugins/KotlinBuildPublishingPlugin.kt` line 180 [Cat-A]: `setUrl(repoUrl)`
- `repo/gradle-build-conventions/gradle-plugins-common/src/test/kotlin/GradlePluginTests.kt` line 43 [Cat-A]: `setUrl("https://repo.gradle.org/gradle/libs-releases")`
- `repo/gradle-build-conventions/gradle-plugins-common/src/test/kotlin/GradlePluginTests.kt` line 67 [Cat-A]: `setUrl("https://repo.gradle.org/gradle/libs-releases")`
- `repo/gradle-build-conventions/settings.gradle.kts` line 10 [Cat-A]: `setUrl("https://redirector.kotlinlang.org/maven/kotlin-dependencies")`
- `repo/gradle-build-conventions/swc-configuration/build.gradle.kts` line 11 [Cat-A]: `mavenCentral { setUrl("https://cache-redirector.jetbrains.com/maven-central") }`
- `repo/gradle-build-conventions/test-federation-convention/codegen.gradle.kts` line 20 [Cat-A]: `mavenCentral { setUrl("https://cache-redirector.jetbrains.com/maven-central") }`
- `repo/gradle-settings-conventions/settings.gradle.kts` line 12 [Cat-A]: `setUrl("https://redirector.kotlinlang.org/maven/kotlin-dependencies")`
- `repo/kotlin-build-helpers/settings.gradle.kts` line 3 [Cat-A]: `mavenCentral { setUrl("https://cache-redirector.jetbrains.com/maven-central") }`
- `repo/kotlin-build-helpers/src/repositories.kt` line 13 [Cat-A]: `repository.setUrl("https://github.com/$ghUser/$repo/archive/refs/tags/")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 31 [Cat-A]: `repository.setUrl("https://github.com/$ghUser/$repo/releases/download/")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 49 [Cat-A]: `repository.setUrl("https://github.com/$ghUser/$repo/archive/")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 67 [Cat-A]: `repository.setUrl("https://redirector.kotlinlang.org/maven/kotlin-dependencies")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 95 [Cat-A]: `repository.setUrl(intellijRepo)`
- `repo/kotlin-build-helpers/src/repositories.kt` line 109 [Cat-A]: `repository.setUrl("https://packages.jetbrains.team/maven/p/ij/intellij-dependencies")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 130 [Cat-A]: `repository.setUrl("https://download.jetbrains.com/teamcity-repository")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 158 [Cat-A]: `repository.setUrl("https://repo.gradle.org/gradle/libs-releases")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 183 [Cat-A]: `repository.setUrl("https://packages.jetbrains.team/maven/p/plan/litmuskt")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 197 [Cat-A]: `repository.setUrl("https://redirector.kotlinlang.org/maven/kotlin-ide-plugin-dependencies")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 214 [Cat-A]: `repository.setUrl("https://archive.mozilla.org/pub/firefox/releases/")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 232 [Cat-A]: `repository.setUrl("https://packages.jetbrains.team/files/p/kt/kotlin-file-dependencies/javascriptcore/")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 250 [Cat-A]: `repository.setUrl("https://cache-redirector.jetbrains.com/nodejs.org/dist")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 268 [Cat-A]: `repository.setUrl("https://cache-redirector.jetbrains.com/github.com/yarnpkg/yarn/releases/download")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 286 [Cat-A]: `repository.setUrl("https://cache-redirector.jetbrains.com/github.com/WebAssembly/binaryen/releases/download")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 304 [Cat-A]: `repository.setUrl("https://cache-redirector.jetbrains.com/storage.googleapis.com/chromium-v8/official/canary")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 321 [Cat-A]: `repository.setUrl("https://dl.google.com/android/repository")`
- `repo/kotlin-build-helpers/src/repositories.kt` line 353 [Cat-A]: `repository.setUrl("https://dl.google.com/android/repository/sys-img/android")`

## Cat-A `setExecutable(...)` — `java.io.File.setExecutable(boolean)` (JDK)

Receivers are `java.io.File` (`file.setExecutable(true)`, `protocFile.setExecutable(true)`, `clangArgsDumpScript.setExecutable(true)`), the JDK file-permission API — not `org.gradle.api.tasks.compile.ForkOptions.executable`. No change.

- `kotlin-native/tools/degrade/degrade.init.gradle.kts` line 170 [Cat-A]: `file.setExecutable(true)`
- `libraries/tools/kotlin-gradle-plugin-idea-proto/build.gradle.kts` line 115 [Cat-A]: `protocFile.setExecutable(true)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt` line 100 [Cat-A]: `clangArgsDumpScript.setExecutable(true)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt` line 106 [Cat-A]: `ldArgsDumpScript.setExecutable(true)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/nodejs/NodeJsSetupTask.kt` line 54 [Cat-A]: `File(executable.get()).setExecutable(true)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/swc/SwcSetupTask.kt` line 43 [Cat-A]: `File(executable.get()).setExecutable(true)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/binaryen/BinaryenSetupTask.kt` line 49 [Cat-A]: `File(executable.get()).setExecutable(true)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/wasm/d8/D8SetupTask.kt` line 46 [Cat-A]: `File(executable.get()).setExecutable(true)`
- `wasm/wasm.tests/build.gradle.kts` line 57 [Cat-A]: `setExecutable(true)`

## Cat-A `isEnabled(...)` — Kotlin/Gradle-logger APIs, not `BuildCache.enabled`

Receivers are `HostManager.isEnabled(KonanTarget)`, `Kapt3GradleSubplugin.isEnabled(project)`, and `org.gradle.api.logging.Logger.isEnabled(LogLevel)` — none is `org.gradle.caching.configuration.BuildCache.isEnabled()`. No change.

- `kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/dependencies/NativeDependenciesDownloader.kt` line 61 [Cat-A]: `dependencyProcessor.showInfo = logger.isEnabled(LogLevel.INFO)`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/abi/AbiValidationKmpIT.kt` line 205 [Cat-A]: `Assumptions.assumeTrue(HostManager().isEnabled(KonanTarget.MACOS_ARM64))`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/cinterop-MetadataDependencyTransformation-kt-50952/p1/build.gradle.kts` line 23 [Cat-A]: `if (!HostManager().isEnabled(target.konanTarget)) {`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/cinterop-MetadataDependencyTransformation-kt-50952/p2/build.gradle.kts` line 20 [Cat-A]: `if (!HostManager().isEnabled(konanTarget)) {`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/commonize-kt-50847-cinterop-missing-in-supported-target/build.gradle.kts` line 20 [Cat-A]: `if (!HostManager().isEnabled(target.konanTarget)) {`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/kapt/Kapt3KotlinGradleSubplugin.kt` line 531 [Cat-A]: `val isKapt3Enabled = Kapt3GradleSubplugin.isEnabled(project)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/statistics/FusMetrics.kt` line 416 [Cat-A]: `HostManager().isEnabled(compilation.target.konanTarget)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/android/AndroidProjectHandler.kt` line 256 [Cat-A]: `if (Kapt3GradleSubplugin.isEnabled(project)) {`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/KotlinNativeTarget.kt` line 48 [Cat-A]: `val isSupportedHost = hostManager.isEnabled(konanTarget)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/KotlinNativeTargetPreset.kt` line 135 [Cat-A]: `HostManager().isEnabled(this)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/KotlinNativeTargetPreset.kt` line 159 [Cat-A]: `get() = if (HostManager.hostIsSupported) HostManager().isEnabled(this) else false`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/internal/PlatformLibrariesGenerator.kt` line 185 [Cat-A]: `if (!HostManager().isEnabled(konanTarget)) {`
- `libraries/tools/kotlin-gradle-plugin/src/test/kotlin/org/jetbrains/kotlin/gradle/statistics/TestLogger.kt` line 59 [Cat-A]: `override fun isEnabled(level: LogLevel?): Boolean = true`
- `libraries/tools/kotlin-gradle-plugin/src/test/kotlin/org/jetbrains/kotlin/testhelpers/StubLogger.kt` line 287 [Cat-A]: `override fun isEnabled(level: LogLevel?): Boolean {`
- `native/kotlin-test-native-xctest/build.gradle.kts` line 102 [Cat-A]: `if (hostManager.isEnabled(target.konanTarget)) add(target)`

## Cat-A `setSource(...)` — `SourceTask.setSource(Object)`, not the javadoc scalar

`org.gradle.api.tasks.SourceTask.setSource(Object)` (the project's `override fun setSource(vararg sources: Any)` in `AbstractKotlinCompileTool`/`KotlinCompile`, `super.setSource(...)`, and test calls). `SourceTask.source` is not in the migration data; only the unrelated `org.gradle.external.javadoc.MinimalJavadocOptions.setSource(String)` was removed. No change.

- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/AbstractKotlinCompileTool.kt` line 67 [Cat-A]: `override fun setSource(vararg sources: Any) {`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/KotlinCompile.kt` line 517 [Cat-A]: `override fun setSource(vararg sources: Any) {`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/KotlinCompile.kt` line 520 [Cat-A]: `super.setSource(*sources)`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/KotlinCompileApiTest.kt` line 69 [Cat-A]: `taskApi.setSource(sourcePath)`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/KotlinCompileApiTest.kt` line 76 [Cat-A]: `taskApi.setSource(sourcePath, sourcesDir)`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/KotlinCompileToolTest.kt` line 58 [Cat-A]: `task.setSource(kotlinSourceFiles[2])`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/KotlinCompileToolTest.kt` line 92 [Cat-A]: `task.setSource(javaSourceFiles[2])`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/KotlinCompileToolTest.kt` line 128 [Cat-A]: `task.setSource(scriptingSourceFiles[2])`

## Cat-A `setIncludes`/`setExcludes` — `PatternFilterable`/`ConfigurableFileTree`, not migrated

`org.gradle.api.tasks.util.PatternFilterable.setIncludes/setExcludes(Iterable<String>)` (the project's `override` in `AbstractKotlinCompileTool` and `sourceFileFilter.setIncludes(...)`) and `ConfigurableFileTree.setIncludes` (`inputFiles.setIncludes(...)` in `runtime/build.gradle.kts`). Neither is migrated; only `JacocoTaskExtension.setIncludes/setExcludes(List)` were removed. No change.

- `kotlin-native/runtime/build.gradle.kts` line 215 [Cat-A]: `inputFiles.setIncludes(sources)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/AbstractKotlinCompileTool.kt` line 81 [Cat-A]: `final override fun setIncludes(includes: Iterable<String>): PatternFilterable = also {`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/AbstractKotlinCompileTool.kt` line 82 [Cat-A]: `sourceFileFilter.setIncludes(includes)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/AbstractKotlinCompileTool.kt` line 85 [Cat-A]: `final override fun setExcludes(excludes: Iterable<String>): PatternFilterable = also {`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/tasks/AbstractKotlinCompileTool.kt` line 86 [Cat-A]: `sourceFileFilter.setExcludes(excludes)`

## Cat-A `setDebug(true)` — nullable non-Gradle options in integration-test source

`options?.setDebug(true)` on a nullable SwiftPM/native options object; `CompileOptions` is never accessed as a nullable `options?`. Integration-test source, not part of the `help`/`assemble` build. No change.

- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/apple/SwiftPMImportPopularSwiftPMDependenciesTests.kt` line 171 [Cat-A]: `options?.setDebug(true)`

## Cat-A `setArgs`/`setClasspath` — the project's own `KotlinJvmRunDsl` API

`KotlinJvmRun.kt` 146/156 are `override fun setArgs/setClasspath` **declarations** on the project's `KotlinJvmRunDsl` interface; the `KotlinJvmRunTest` sites call them via `mainRun { }`. The genuinely-removed `JavaExec.setArgs/setClasspath` **call sites** inside `KotlinJvmRunDslImpl` (orig. lines 147/155) were rewritten to `getArgs().set(...)` / `getClasspath().setFrom(...)`. No change to the project DSL declarations/calls.

- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/kotlin-js-browser-project/app/build.gradle.kts` line 65 [Cat-A]: `this.setArgs(listOf("./$projectName.js"))`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/Npm.kt` line 122 [Cat-A]: `execSpec.setArgs(arguments)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/testing/playwright/PlaywrightTestExecutor.kt` line 99 [Cat-A]: `if (runner.launchArgs.isNotEmpty()) setArgs(runner.launchArgs)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/yarn/YarnBasics.kt` line 60 [Cat-A]: `exec.setArgs(arguments)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/yarn/YarnBasics.kt` line 63 [Cat-A]: `exec.setArgs(listOf(command) + arguments)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/jvm/tasks/KotlinJvmRun.kt` line 146 [Cat-A]: `override fun setArgs(args: Iterable<*>) {`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/jvm/tasks/KotlinJvmRun.kt` line 156 [Cat-A]: `override fun setClasspath(classpath: FileCollection) {`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/KotlinJvmRunTest.kt` line 69 [Cat-A]: `setArgs(listOf("1", "2"))`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/KotlinJvmRunTest.kt` line 149 [Cat-A]: `setClasspath(project.files("a.jar", "b.jar"))`

## Cat-C `+=` in `.gradle.kts` — survives via `org.gradle.kotlin.dsl.plusAssign`

`prop += element` / `prop += listOf(...)` on `ListProperty`/`SetProperty` (`args`, `excludePatterns`, `jvmArgumentProviders`) keeps compiling in `.gradle.kts` via the implicitly-imported `org.gradle.kotlin.dsl.plusAssign`. Per the absolute operator/assignment rule in MIGRATION_RULES.md these are left unchanged (rewriting to `.add(...)` would be a defect).

- `build.gradle.kts` line 849 [Cat-C]: `args += listOf("--network-concurrency", "1", "--mutex", "network")`
- `libraries/kotlin.test/build.gradle.kts` line 331 [Cat-C]: `filter.excludePatterns += "*ContributorTest"`
- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/share-foreign-java-nullability-annotations.gradle.kts` line 29 [Cat-C]: `jvmArgumentProviders += CommandLineArgumentProvider {`
- `repo/gradle-build-conventions/java-flight-recorder/src/main/kotlin/java-flight-recorder.gradle.kts` line 19 [Cat-C]: `testTask.jvmArgumentProviders += objects.newInstance<JfrArgumentProvider>().apply {`
- `repo/gradle-build-conventions/test-data-manager-convention/src/main/kotlin/test-data-manager.gradle.kts` line 96 [Cat-C]: `jvmArgumentProviders += testTask.jvmArgumentProviders`
- `wasm/wasm.tests/build.gradle.kts` line 343 [Cat-C]: `jvmArgumentProviders += objects.newInstance<SystemPropertyClasspathProvider>().apply {`
- `wasm/wasm.tests/build.gradle.kts` line 355 [Cat-C]: `jvmArgumentProviders += objects.newInstance<SystemPropertyClasspathProvider>().apply {`
- `wasm/wasm.tests/build.gradle.kts` line 365 [Cat-C]: `jvmArgumentProviders += objects.newInstance<SystemPropertyClasspathProvider>().apply {`
- `wasm/wasm.tests/build.gradle.kts` line 376 [Cat-C]: `jvmArgumentProviders += objects.newInstance<SystemPropertyClasspathProvider>().apply {`

## Cat-C `jvmArgumentProviders +=` in `kotlin-dsl` convention `.kt` — survives via `plusAssign`

`+=` on a `ListProperty<CommandLineArgumentProvider>` in `repo/gradle-build-conventions` sources, which apply `kotlin-dsl` so `org.gradle.kotlin.dsl.plusAssign` is on the classpath. Preserved per the absolute operator rule; a missing import (if any) is added in task 07, never rewritten to `.add(...)`.

- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/setupIrJsBoxTests.kt` line 50 [Cat-C]: `jvmArgumentProviders += project.objects.newInstance<SystemPropertyClasspathProvider>().apply {`
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/jsTest.kt` line 39 [Cat-C]: `jvmArgumentProviders += project.objects.newInstance<SystemPropertyClasspathProvider>().apply {`

## Cat-C `+=` inside Kotlin string literals — Groovy build-script test fixtures

`args += [...]` / `arguments += [...]` appear inside multi-line Kotlin string literals holding Groovy build-script text for integration-test fixtures (leading `|`, Groovy `[k: v]`/`[...]`). Test data, not compiled Kotlin. No change.

- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/Kotlin2JsGradlePluginIT.kt` line 98 [Cat-C]: `|    args += ["test", "'Hello, World'"]`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/Kotlin2JsGradlePluginIT.kt` line 371 [Cat-C]: `|    args += ["test", "'Hello, World'"]`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/kotlin/org/jetbrains/kotlin/gradle/android/KaptAndroidIT.kt` line 101 [Cat-C]: `arguments += ["enable.some.test.option": "true"]`

## Cat-C `+=` in `src/test/resources/testProject` sample projects — Android/fixture

`excludes += ...` is Android `packagingOptions { }` (AGP `PackagingOptions`, not `JacocoTaskExtension`) and `options.compilerArgs += [...]` is Groovy in a standalone sample project. These `testProject/**` scripts are integration-test fixtures pinned to their own Gradle/AGP versions, not part of the migrated build. Out of scope.

- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/AndroidSimpleComposeApp/build.gradle.kts` line 44 [Cat-C]: `excludes += "META-INF/kotlinx_coroutines_core.version"`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/JBComposeApp/composeApp/build.gradle.kts` line 56 [Cat-C]: `excludes += "/META-INF/{AL2.0,LGPL2.1}"`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/kapt2/android-databinding/app/build.gradle` line 34 [Cat-C]: `excludes += "META-INF/kotlinx_coroutines_core.version"`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/kapt2/android-databinding/library/build.gradle` line 31 [Cat-C]: `excludes += "META-INF/kotlinx_coroutines_core.version"`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/src/test/resources/testProject/kapt2/jpms-module/build.gradle` line 34 [Cat-C]: `options.compilerArgs += [`

## Cat-D `prop = value` assignments — detect-only, resolved by the compiler in tasks 07/08

Per the workflow, Cat-D assignments are never auto-rewritten: `prop = value` stays valid via the Kotlin DSL `assign` overload wherever it is active, and the remaining sites (plain Kotlin modules without the overload, e.g. parts of `kotlin-gradle-plugin/src/common`) surface as compile errors fixed in tasks 07/08. Left as-is here.

- `kotlin-native/build-tools/src/main/kotlin/org/jetbrains/kotlin/ExecLlvm.kt` line 19 [Cat-D]: `executable = platformManager.resolveLlvmUtility(utility)`
- `kotlin-native/performance/buildSrc/src/main/kotlin/RunKotlinNativeTask.kt` line 31 [Cat-D]: `standardOutput = output`
- `kotlin-native/performance/buildSrc/src/main/kotlin/RunKotlinNativeTask.kt` line 145 [Cat-D]: `executable = "cset"`
- `kotlin-native/performance/buildSrc/src/main/kotlin/SwiftBuildTask.kt` line 81 [Cat-D]: `standardOutput = this@apply`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/exec.kt` line 39 [Cat-D]: `exec.standardOutput = stdoutOutputPipe`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/exec.kt` line 40 [Cat-D]: `exec.errorOutput = errorOutput`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/publishing/Publishing.kt` line 152 [Cat-D]: `artifactId = kotlinComponent.defaultArtifactId`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpackRunner.kt` line 107 [Cat-D]: `execSpec.standardOutput = TCServiceMessageOutputStreamHandler(`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpackRunner.kt` line 113 [Cat-D]: `execSpec.errorOutput = TCServiceMessageOutputStreamHandler(`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/webpack/KotlinWebpackRunner.kt` line 131 [Cat-D]: `execSpec.args = nodeArgs + modules.require(tool) + args`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/jvm/KotlinJvmBinariesDsl.kt` line 342 [Cat-D]: `task.classpath = jarOnlyClasspath(jvmCompilation, compilationJarTask)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/jvm/KotlinJvmBinariesDsl.kt` line 345 [Cat-D]: `task.applicationName = jvmBinarySpec.applicationName.get()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/jvm/KotlinJvmBinariesDsl.kt` line 346 [Cat-D]: `task.outputDir = project.layout.buildDirectory.dir("${distributionName}/scripts").get().asFile`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/jvm/KotlinJvmBinariesDsl.kt` line 347 [Cat-D]: `task.executableDir = jvmBinarySpec.executableDir.get()`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/jvm/KotlinJvmBinariesDsl.kt` line 348 [Cat-D]: `task.defaultJvmOpts = jvmBinarySpec.applicationDefaultJvmArgs.get()`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/dependencyResolutionTests/MavenRepositories.kt` line 26 [Cat-D]: `return maven { it.url = java.io.File(buildRepo).toURI() }`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/diagnosticsTests/AndroidPublicationNotConfiguredTest.kt` line 57 [Cat-D]: `publication.groupId = "com.example"`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/diagnosticsTests/AndroidPublicationNotConfiguredTest.kt` line 58 [Cat-D]: `publication.artifactId = "lib"`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/unitTests/diagnosticsTests/AndroidPublicationNotConfiguredTest.kt` line 59 [Cat-D]: `publication.version = "1.0"`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/utils/processes/ExecAsyncHandleTest.kt` line 64 [Cat-D]: `standardOutput = processStdout`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/utils/processes/ExecAsyncHandleTest.kt` line 65 [Cat-D]: `errorOutput = processStderr`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/utils/processes/ExecAsyncHandleTest.kt` line 91 [Cat-D]: `standardOutput = processStdout`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/utils/processes/ExecAsyncHandleTest.kt` line 92 [Cat-D]: `standardInput = stdinForProcess`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/utils/processes/ExecAsyncHandleTest.kt` line 146 [Cat-D]: `executable = "no_such_command"`
- `libraries/tools/kotlin-gradle-plugin/src/functionalTest/kotlin/org/jetbrains/kotlin/gradle/utils/processes/ExecAsyncHandleTest.kt` line 250 [Cat-D]: `it.executable = currentJavaExecutable`
- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/LibrariesCommon.kt` line 57 [Cat-D]: `classpath = objects.fileCollection().from()`
- `repo/gradle-build-conventions/buildsrc-compat/src/main/kotlin/localDependencies.kt` line 57 [Cat-D]: `url = baseDir.toURI()`
- `repo/gradle-build-conventions/generators/src/main/kotlin/generatorTasks.kt` line 104 [Cat-D]: `workingDir = rootDir`
- `repo/gradle-build-conventions/gradle-plugins-common/src/main/kotlin/gradle/GradleCommon.kt` line 893 [Cat-D]: `classpath = classpath.filter {`
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/ProjectTestsExtension.kt` line 261 [Cat-D]: `this.args = buildList {`
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/generalTestTask.kt` line 113 [Cat-D]: `classpath = sourceSets.getByName("test").runtimeClasspath`
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/generalTestTask.kt` line 114 [Cat-D]: `testClassesDirs = sourceSets.getByName("test").output.classesDirs`
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/generalTestTask.kt` line 222 [Cat-D]: `maxHeapSize = "${maxHeapSizeMb ?: (memoryPerTestProcessMb - maxMetaspaceSizeMb - reservedCodeCacheSizeMb)}m"`
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/generalTestTask.kt` line 225 [Cat-D]: `minHeapSize = "${minHeapSizeMb}m"`
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/generalTestTask.kt` line 277 [Cat-D]: `maxParallelForks =`
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/nativeTest.kt` line 362 [Cat-D]: `workingDir = project.rootDir`
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/testCodebaseTask.kt` line 52 [Cat-D]: `testClassesDirs = codebaseTest.output.classesDirs`

## Cat-E `.remove`/`.removeAll`/`.filterKeys`/`.filterValues` — resolved by the compiler in tasks 07/08

Invoked either on a `get()`-resolved snapshot / plain local map (e.g. `System.getenv()` copies, `data.getTags()` results) or on a now-lazy `MapProperty`/`ListProperty` where the op no longer exists. The correct treatment depends on the post-migration receiver type, so these are left for the compile-driven passes (tasks 07/08).

- `analysis/analysis-tools/deprecated-k1-frontend-internals-for-ide-generated/build.gradle.kts` line 14 [Cat-E]: `options.compilerArgs.remove("-Werror")`
- `libraries/tools/abi-validation/kgp-integration-tests/build.gradle.kts` line 10 [Cat-E]: `environment.remove("KONAN_DATA_DIR")`
- `libraries/tools/kotlin-gradle-plugin-integration-tests/build.gradle.kts` line 393 [Cat-E]: `environment.remove("KONAN_DATA_DIR")`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/compilerRunner/CompilerSystemPropertiesService.kt` line 52 [Cat-E]: `properties.remove(it)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/internal/kapt/Kapt3KotlinGradleSubplugin.kt` line 371 [Cat-E]: `options.compilerArgumentProviders.removeAll(androidVariantData.annotationProcessorOptionProviders)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/ComputeLocalPackageDependencyInputFiles.kt` line 85 [Cat-E]: `exec.environment.remove(it)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/FetchSyntheticImportProjectPackages.kt` line 132 [Cat-E]: `exec.environment.remove(key)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt` line 155 [Cat-E]: `exec.environment.remove(it)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/plugin/mpp/apple/swiftimport/XcodebuildDefFileWorkAction.kt` line 164 [Cat-E]: `exec.environment.remove(it)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/report/BuildReportsService.kt` line 376 [Cat-E]: `val containsFirstTag = tags.remove(firstTag)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/report/BuildReportsService.kt` line 377 [Cat-E]: `val containsSecondTag = tags.remove(secondTag)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/native/tasks/KotlinNativeTest.kt` line 97 [Cat-E]: `get() = environment.filterKeys(trackedEnvironmentVariablesKeys::contains)`
- `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/internal/compilerRunner/native/KotlinNativeToolRunner.kt` line 121 [Cat-E]: `toolSpec.environmentBlacklist.forEach { spec.environment.remove(it) }`
- `native/native.tests/klib-compatibility/build.gradle.kts` line 139 [Cat-E]: `systemProperties.remove("kotlin.internal.native.test.compat.customCompilerDist")`
- `native/native.tests/klib-compatibility/build.gradle.kts` line 140 [Cat-E]: `systemProperties.remove("kotlin.internal.native.test.compat.customCompilerClasspath")`
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/generalTestTask.kt` line 258 [Cat-E]: `filter.excludePatterns.removeAll(parallelTestsExcludes)`
- `repo/gradle-build-conventions/project-tests-convention/src/main/kotlin/nativeTest.kt` line 451 [Cat-E]: `systemProperties.filterKeys { it.startsWith("junit.jupiter") }.toSortedMap().forEach { (key, value) ->`
- `repo/gradle-build-conventions/test-data-manager-convention/src/main/kotlin/test-data-manager.gradle.kts` line 113 [Cat-E]: `systemProperties = testTask.systemProperties.filterKeys { !it.startsWith("java.security.") }`

