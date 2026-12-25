# .github-workflows-build.yml-name: Build GlassVM Android APK (All-in-One)

on:
  push:
    branches: [ "main", "master" ]
  workflow_dispatch:

jobs:
  build:
    name: Build Debug APK
    runs-on: ubuntu-latest

    steps:
      - name: Generate GlassVM Project Files
        run: |
          set -e
          cat <<'GLASSVM_EOF' > "settings.gradle.kts"
          pluginManagement {
              repositories {
                  google()
                  mavenCentral()
                  gradlePluginPortal()
              }
          }

          dependencyResolutionManagement {
              repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
              repositories {
                  google()
                  mavenCentral()
              }
          }

          rootProject.name = "GlassVMManager"
          include(":app")
          GLASSVM_EOF

          cat <<'GLASSVM_EOF' > "build.gradle.kts"
          plugins {
              id("com.android.application") version "8.5.2" apply false
              id("org.jetbrains.kotlin.android") version "1.9.24" apply false
          }
          GLASSVM_EOF

          cat <<'GLASSVM_EOF' > "gradle.properties"
          org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
          android.useAndroidX=true
          kotlin.code.style=official
          android.nonTransitiveRClass=true
          GLASSVM_EOF

          mkdir -p "app"
          cat <<'GLASSVM_EOF' > "app/build.gradle.kts"
          plugins {
              id("com.android.application")
              id("org.jetbrains.kotlin.android")
          }

          android {
              namespace = "com.glassvm.manager"
              compileSdk = 34

              defaultConfig {
                  applicationId = "com.glassvm.manager"
                  minSdk = 26
                  targetSdk = 34
                  versionCode = 1
                  versionName = "1.0.0"

                  vectorDrawables {
                      useSupportLibrary = true
                  }
              }

              buildTypes {
                  release {
                      isMinifyEnabled = false
                      proguardFiles(
                          getDefaultProguardFile("proguard-android-optimize.txt"),
                          "proguard-rules.pro"
                      )
                  }
              }

              compileOptions {
                  sourceCompatibility = JavaVersion.VERSION_17
                  targetCompatibility = JavaVersion.VERSION_17
              }

              kotlinOptions {
                  jvmTarget = "17"
              }

              buildFeatures {
                  compose = true
              }

              composeOptions {
                  kotlinCompilerExtensionVersion = "1.5.14"
              }

              packaging {
                  resources {
                      excludes += "/META-INF/{AL2.0,LGPL2.1}"
                  }
              }
          }

          dependencies {
              val composeBom = platform("androidx.compose:compose-bom:2024.06.00")
              implementation(composeBom)
              androidTestImplementation(composeBom)

              implementation("androidx.core:core-ktx:1.13.1")
              implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.8.2")
              implementation("androidx.activity:activity-compose:1.9.0")

              implementation("androidx.compose.ui:ui")
              implementation("androidx.compose.ui:ui-graphics")
              implementation("androidx.compose.ui:ui-tooling-preview")
              implementation("androidx.compose.material3:material3")
              implementation("androidx.compose.material:material-icons-extended")

              debugImplementation("androidx.compose.ui:ui-tooling")
          }
          GLASSVM_EOF

          mkdir -p "app"
          cat <<'GLASSVM_EOF' > "app/proguard-rules.pro"
          # Preserve classes if release minification is enabled later.
          GLASSVM_EOF

          mkdir -p "app/src/main"
          cat <<'GLASSVM_EOF' > "app/src/main/AndroidManifest.xml"
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">

              <queries>
                  <intent>
                      <action android:name="android.intent.action.MAIN" />
                      <category android:name="android.intent.category.LAUNCHER" />
                  </intent>
              </queries>

              <application
                  android:allowBackup="true"
                  android:icon="@mipmap/ic_launcher"
                  android:label="@string/app_name"
                  android:roundIcon="@mipmap/ic_launcher"
                  android:supportsRtl="true"
                  android:theme="@style/Theme.GlassVMManager">
                  <activity
                      android:name=".MainActivity"
                      android:exported="true"
                      android:theme="@style/Theme.GlassVMManager"
                      android:windowSoftInputMode="adjustResize">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>

          </manifest>
          GLASSVM_EOF

          mkdir -p "app/src/main/res/values"
          cat <<'GLASSVM_EOF' > "app/src/main/res/values/strings.xml"
          <resources>
              <string name="app_name">GlassVM 17</string>
          </resources>
          GLASSVM_EOF

          mkdir -p "app/src/main/res/values"
          cat <<'GLASSVM_EOF' > "app/src/main/res/values/themes.xml"
          <?xml version="1.0" encoding="utf-8"?>
          <resources>
              <style name="Theme.GlassVMManager" parent="android:Theme.Material.NoActionBar">
                  <item name="android:statusBarColor">@android:color/transparent</item>
                  <item name="android:navigationBarColor">@android:color/transparent</item>
                  <item name="android:windowBackground">#060914</item>
              </style>
          </resources>
          GLASSVM_EOF

          mkdir -p "app/src/main/res/mipmap-anydpi-v26"
          cat <<'GLASSVM_EOF' > "app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml"
          <?xml version="1.0" encoding="utf-8"?>
          <adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
              <background android:drawable="@drawable/ic_launcher_background" />
              <foreground android:drawable="@drawable/ic_launcher_foreground" />
          </adaptive-icon>
          GLASSVM_EOF

          mkdir -p "app/src/main/res/drawable"
          cat <<'GLASSVM_EOF' > "app/src/main/res/drawable/ic_launcher_background.xml"
          <?xml version="1.0" encoding="utf-8"?>
          <vector xmlns:android="http://schemas.android.com/apk/res/android"
              android:width="108dp"
              android:height="108dp"
              android:viewportWidth="108"
              android:viewportHeight="108">
              <path
                  android:fillColor="#0B1026"
                  android:pathData="M0,0h108v108h-108z" />
              <path
                  android:fillColor="#183153"
                  android:fillAlpha="0.65"
                  android:pathData="M54,10 A44,44 0 1,1 53.9,10 Z" />
              <path
                  android:fillColor="#22D3EE"
                  android:fillAlpha="0.22"
                  android:pathData="M18,22 A36,36 0 1,1 17.9,22 Z" />
          </vector>
          GLASSVM_EOF

          mkdir -p "app/src/main/res/drawable"
          cat <<'GLASSVM_EOF' > "app/src/main/res/drawable/ic_launcher_foreground.xml"
          <?xml version="1.0" encoding="utf-8"?>
          <vector xmlns:android="http://schemas.android.com/apk/res/android"
              android:width="108dp"
              android:height="108dp"
              android:viewportWidth="108"
              android:viewportHeight="108">
              <path
                  android:fillColor="#22D3EE"
                  android:fillAlpha="0.3"
                  android:pathData="M34,30 L74,30 A8,8 0 0,1 82,38 L82,70 A8,8 0 0,1 74,78 L34,78 A8,8 0 0,1 26,70 L26,38 A8,8 0 0,1 34,30 Z"
                  android:strokeColor="#67E8F9"
                  android:strokeWidth="2.5" />
              <path
                  android:fillColor="#FFFFFF"
                  android:pathData="M42,46 L48,46 L54,60 L60,46 L66,46 L56,68 L52,68 Z" />
          </vector>
          GLASSVM_EOF

          mkdir -p "app/src/main/java/com/glassvm/manager/data"
          cat <<'GLASSVM_EOF' > "app/src/main/java/com/glassvm/manager/data/Models.kt"
          package com.glassvm.manager.data

          enum class VmTab(val title: String) {
              DASHBOARD("Dashboard"),
              MAGISK("Magisk"),
              APK_KEYS("APK & Keys"),
              SETTINGS("Settings")
          }

          enum class VmPowerState(val label: String) {
              STOPPED("Stopped"),
              BOOTING("Booting..."),
              RUNNING("Active Profile")
          }

          enum class GlassAccent(val displayName: String, val primaryHex: Long, val secondaryHex: Long) {
              CYAN("Cyan Frost", 0xFF22D3EE, 0xFF3B82F6),
              VIOLET("Neon Violet", 0xFFA78BFA, 0xFFEC4899),
              EMERALD("Emerald Glass", 0xFF34D399, 0xFF06B6D4),
              ROSE("Sunset Rose", 0xFFFB7185, 0xFFA855F7)
          }

          data class DeviceHardwareInfo(
              val totalRamGb: Double,
              val availableRamGb: Double,
              val totalStorageGb: Double,
              val freeStorageGb: Double,
              val cpuCores: Int,
              val deviceModel: String,
              val androidVersion: String
          )

          data class RomProfile(
              val id: String,
              val name: String,
              val subtitle: String,
              val androidLabel: String,
              val sizeHint: String,
              val supportsRootProfile: Boolean
          )

          data class MagiskModuleItem(
              val id: String,
              val name: String,
              val version: String,
              val description: String,
              val enabled: Boolean
          )

          data class SuperuserAppItem(
              val packageName: String,
              val label: String,
              val granted: Boolean
          )

          data class InstalledApkItem(
              val label: String,
              val packageName: String,
              val versionName: String,
              val isSystem: Boolean
          )

          data class DeviceKeyProfile(
              val deviceId: String,
              val androidId: String,
              val modelName: String,
              val manufacturer: String,
              val buildFingerprint: String,
              val signingKeySha256: String
          )

          data class VmSettingsState(
              val selectedRomId: String = "android_17_preview",
              val ramCapGb: Int = 12,
              val dynamicStorageEnabled: Boolean = true,
              val storageReserveGb: Int = 2,
              val rootEnabled: Boolean = true,
              val zygiskEnabled: Boolean = true,
              val denyListEnabled: Boolean = true,
              val hideRootEnabled: Boolean = true,
              val gpuBoostEnabled: Boolean = true,
              val networkBridgeEnabled: Boolean = true,
              val adbWirelessEnabled: Boolean = false,
              val resolution: String = "1080 x 2400",
              val dpi: Int = 420,
              val refreshRateHz: Int = 120,
              val glassOpacity: Float = 0.14f,
              val accent: GlassAccent = GlassAccent.CYAN,
              val keyProfile: DeviceKeyProfile = DeviceKeyProfile(
                  deviceId = "GVM17-8A4F-9C2D",
                  androidId = "9f4b2c71e80a3d55",
                  modelName = "Pixel 9 Pro VM",
                  manufacturer = "Google",
                  buildFingerprint = "google/komodo/komodo:17/PREVIEW/102400:userdebug/test-keys",
                  signingKeySha256 = "A4:7C:2E:91:F0:B3:66:D8:12:55:CE:89"
              )
          )

          object RomCatalog {
              val profiles = listOf(
                  RomProfile(
                      id = "android_17_preview",
                      name = "Android 17 Glass ROM",
                      subtitle = "Full VM profile layout • Root & Magisk ready config",
                      androidLabel = "ROM 17 Profile",
                      sizeHint = "Uses free device storage dynamically",
                      supportsRootProfile = true
                  ),
                  RomProfile(
                      id = "android_16_stable",
                      name = "Android 16 Stable Profile",
                      subtitle = "Balanced performance • Compatibility focused",
                      androidLabel = "ROM 16 Profile",
                      sizeHint = "Dynamic sparse disk mode",
                      supportsRootProfile = true
                  ),
                  RomProfile(
                      id = "custom_gsi_rom",
                      name = "Custom GSI / External Image",
                      subtitle = "Bring your own compatible VM/AVF system image",
                      androidLabel = "Custom ROM",
                      sizeHint = "Variable image size",
                      supportsRootProfile = true
                  )
              )

              val defaultModules = listOf(
                  MagiskModuleItem(
                      id = "shamiko",
                      name = "Shamiko (Hide Root)",
                      version = "v1.1.1",
                      description = "Conceal Magisk & Zygisk traces in supported guest environments.",
                      enabled = true
                  ),
                  MagiskModuleItem(
                      id = "play_integrity",
                      name = "Play Integrity Fix",
                      version = "v18.2",
                      description = "Device fingerprint profile manager for guest ROM testing.",
                      enabled = true
                  ),
                  MagiskModuleItem(
                      id = "lsposed",
                      name = "LSPosed Zygisk",
                      version = "v1.9.3",
                      description = "Module hook configuration profile for virtualized Android.",
                      enabled = false
                  ),
                  MagiskModuleItem(
                      id = "busybox",
                      name = "BusyBox NDK",
                      version = "v1.36.1",
                      description = "Unix command line utilities profile for developer workflows.",
                      enabled = true
                  )
              )
          }
          GLASSVM_EOF

          mkdir -p "app/src/main/java/com/glassvm/manager/data"
          cat <<'GLASSVM_EOF' > "app/src/main/java/com/glassvm/manager/data/SystemInspector.kt"
          package com.glassvm.manager.data

          import android.app.ActivityManager
          import android.content.Context
          import android.content.Intent
          import android.content.pm.ApplicationInfo
          import android.os.Build
          import android.os.Environment
          import android.os.StatFs
          import java.security.SecureRandom
          import java.util.Locale

          object SystemInspector {

              private const val BYTES_PER_GB = 1024.0 * 1024.0 * 1024.0
              private val random = SecureRandom()

              fun getHardwareInfo(context: Context): DeviceHardwareInfo {
                  val activityManager = context.getSystemService(Context.ACTIVITY_SERVICE) as ActivityManager
                  val memoryInfo = ActivityManager.MemoryInfo()
                  activityManager.getMemoryInfo(memoryInfo)

                  val statFs = StatFs(Environment.getDataDirectory().path)
                  val totalStorage = statFs.totalBytes / BYTES_PER_GB
                  val freeStorage = statFs.availableBytes / BYTES_PER_GB

                  return DeviceHardwareInfo(
                      totalRamGb = memoryInfo.totalMem / BYTES_PER_GB,
                      availableRamGb = memoryInfo.availMem / BYTES_PER_GB,
                      totalStorageGb = totalStorage,
                      freeStorageGb = freeStorage,
                      cpuCores = Runtime.getRuntime().availableProcessors(),
                      deviceModel = "${Build.MANUFACTURER.replaceFirstChar { it.uppercase() }} ${Build.MODEL}",
                      androidVersion = "Android ${Build.VERSION.RELEASE} (SDK ${Build.VERSION.SDK_INT})"
                  )
              }

              fun getInstalledApps(context: Context): List<InstalledApkItem> {
                  val pm = context.packageManager
                  val mainIntent = Intent(Intent.ACTION_MAIN, null).apply {
                      addCategory(Intent.CATEGORY_LAUNCHER)
                  }
                  val resolved = pm.queryIntentActivities(mainIntent, 0)
                  val seen = mutableSetOf<String>()
                  val result = mutableListOf<InstalledApkItem>()

                  for (info in resolved) {
                      val pkg = info.activityInfo.packageName
                      if (!seen.add(pkg)) continue
                      val label = info.loadLabel(pm)?.toString() ?: pkg
                      val isSystem = (info.activityInfo.applicationInfo.flags and ApplicationInfo.FLAG_SYSTEM) != 0
                      val version = try {
                          pm.getPackageInfo(pkg, 0).versionName ?: "1.0"
                      } catch (_: Exception) {
                          "1.0"
                      }
                      result.add(
                          InstalledApkItem(
                              label = label,
                              packageName = pkg,
                              versionName = version,
                              isSystem = isSystem
                          )
                      )
                  }

                  return result.sortedWith(compareBy<InstalledApkItem> { it.isSystem }.thenBy { it.label.lowercase(Locale.ROOT) })
              }

              fun generateRandomKeyProfile(): DeviceKeyProfile {
                  val models = listOf(
                      "Pixel 9 Pro VM" to "Google",
                      "Galaxy S25 Ultra VM" to "Samsung",
                      "OnePlus 13 VM" to "OnePlus",
                      "Xiaomi 15 Pro VM" to "Xiaomi"
                  )
                  val (model, manufacturer) = models[random.nextInt(models.size)]
                  val deviceId = "GVM17-${randomHex(4).uppercase()}-${randomHex(4).uppercase()}"
                  val androidId = randomHex(16)
                  val buildNum = 100000 + random.nextInt(899999)
                  val slug = model.lowercase(Locale.ROOT).replace(" ", "_").replace("_vm", "")
                  val shaPairs = (1..12).joinToString(":") { randomHex(2).uppercase() }

                  return DeviceKeyProfile(
                      deviceId = deviceId,
                      androidId = androidId,
                      modelName = model,
                      manufacturer = manufacturer,
                      buildFingerprint = "${manufacturer.lowercase(Locale.ROOT)}/$slug/$slug:17/PREVIEW/$buildNum:userdebug/test-keys",
                      signingKeySha256 = shaPairs
                  )
              }

              private fun randomHex(length: Int): String {
                  val chars = "0123456789abcdef"
                  return buildString(length) {
                      repeat(length) {
                          append(chars[random.nextInt(chars.length)])
              
