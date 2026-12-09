# Phone-agent-
Android app jo voice/text command se phone chalata hai, har step se pehle aapse permission leta hai.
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
rootProject.name = "PhoneAgent"
include(":app")

2. build.gradle.kts

plugins {
    id("com.android.application") version "8.5.2" apply false
    id("org.jetbrains.kotlin.android") version "1.9.24" apply false
}

3. gradle.properties

org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official

4. .github/workflows/build.yml

name: Build APK

on:
  push:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - uses: android-actions/setup-android@v3

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.7

      - name: Build debug APK
        run: gradle assembleDebug --no-daemon

      - uses: actions/upload-artifact@v4
        with:
          name: PhoneAgent-APK
          path: app/build/outputs/apk/debug/app-debug.apk

5. app/build.gradle.kts

plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.example.phoneagent"
    compileSdk = 34
    defaultConfig {
        applicationId = "com.example.phoneagent"
        minSdk = 26
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }
}

dependencies {
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1")
}

6. app/src/main/AndroidManifest.xml

<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />

    <queries>
        <intent>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent>
    </queries>

    <application
        android:label="Phone Agent"
        android:theme="@android:style/Theme.Material.Light.DarkActionBar">

        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <service
            android:name=".PhoneAgentService"
            android:exported="false"
            android:label="Phone Agent"
            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE">
            <intent-filter>
                <action android:name="android.accessibilityservice.AccessibilityService" />
            </intent-filter>
            <meta-data
                android:name="android.accessibilityservice"
                android:resource="@xml/accessibility_config" />
        </service>
    </application>
</manifest>

7. app/src/main/res/xml/accessibility_config.xml

<?xml version="1.0" encoding="utf-8"?>
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:accessibilityEventTypes="typeWindowStateChanged"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:accessibilityFlags="flagDefault|flagRetrieveInteractiveWindows"
    android:canRetrieveWindowContent="true"
    android:description="@string/service_desc"
    android:notificationTimeout="100" />

8. app/src/main/res/values/strings.xml

<resources>
    <string name="service_desc">Aapke bole gaye kaam ko phone par karta hai, har step se pehle aapse permission leta hai.</string>
</resources>

9. app/src/main/java/com/example/phoneagent/ClaudeClient.kt

package com.example.phoneagent

import okhttp3.MediaType.Companion.toMediaType
import okhttp3.OkHttpClient
import okhttp3.Request
import okhttp3.RequestBody.Companion.toRequestBody
import org.json.JSONArray
import org.json.JSONObject
import java.util.concurrent.TimeUnit

object ClaudeClient {
    private val http = OkHttpClient.Builder()
        .readTimeout(60, TimeUnit.SECONDS).build()

    private const val SYSTEM = """
You control an Android phone through accessibility actions to complete the user's task.
Each turn you get the task, the actions done so far, and the current screen elements.
Reply with ONLY one JSON object, no other text. Allowed forms:
{"action":"open_app","target":"<app name>","reason":"..."}
{"action":"tap","target":"<exact visible text or description>","reason":"..."}
{"action":"type","target":"<text to type into the focused/editable field>","reason":"..."}
{"action":"scroll","target":"down|up","reason":"..."}
{"action":"back","reason":"..."}
{"action":"home","reason":"..."}
{"action":"done","reason":"<short summary for the user>"}
Rules: one step at a time. Never enter passwords, OTPs, card or bank details.
If the task needs those, or you are stuck, reply with action "done" and explain.
The "reason" must be a short plain sentence the user can read before approving.
"""

    fun nextAction(apiKey: String, userPrompt: String): JSONObject {
        val body = JSONObject()
            .put("model", "claude-sonnet-5-5")
            .put("max_tokens", 300)
            .put("system", SYSTEM)
            .put("messages", JSONArray().put(
                JSONObject().put("role", "user").put("content", userPrompt)))
            .toString().toRequestBody("application/json".toMediaType())

        val req = Request.Builder()
            .url("https://api.anthropic.com/v1/messages")
            .header("x-api-key", apiKey)
            .header("anthropic-version", "2023-06-01")
            .post(body).build()

        http.newCall(req).execute().use { res ->
            val text = res.body?.string().orEmpty()
            if (!res.isSuccessful) error("API error ${res.code}: $text")
            val out = JSONObject(text).getJSONArray("content").getJSONObject(0).getString("text")
            val s = out.indexOf('{'); val e = out.lastIndexOf('}')
            return JSONObject(out.substring(s, e + 1))
        }
    }
}

10. app/src/main/java/com/example/phoneagent/MainActivity.kt

package com.example.phoneagent

import android.app.Activity
import android.content.Intent
import android.os.Bundle
import android.provider.Settings
import android.text.InputType
import android.widget.*

class MainActivity : Activity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val prefs = getSharedPreferences("agent", MODE_PRIVATE)

        val layout = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(48, 48, 48, 48)
        }
        val key = EditText(this).apply {
            hint = "Claude API key"
            inputType = InputType.TYPE_CLASS_TEXT or InputType.TYPE_TEXT_VARIATION_PASSWORD
            setText(prefs.getString("key", ""))
        }
        val task = EditText(this).apply { hint = "Kya karwana hai? (e.g. WhatsApp kholo)" }
        val access = Button(this).apply {
            text = "1. Accessibility ON karo"
            setOnClickListener { startActivity(Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS)) }
        }
        val start = Button(this).apply {
            text = "2. Start"
            setOnClickListener {
                val svc = PhoneAgentService.instance
                if (svc == null) {
                    Toast.makeText(context, "Pehle Accessibility ON karein", Toast.LENGTH_LONG).show()
                } else {
                    prefs.edit().putString("key", key.text.toString()).apply()
                    svc.runTask(task.text.toString(), key.text.toString())
                    moveTaskToBack(true)
                }
            }
        }
        val stop = Button(this).apply {
            text = "Stop"
            setOnClickListener { PhoneAgentService.instance?.stopTask() }
        }
        listOf(key, task, access, start, stop).forEach { layout.addView(it) }
        setContentView(layout)
    }
}

11. app/src/main/java/com/example/phoneagent/PhoneAgentService.kt

package com.example.phoneagent

import android.accessibilityservice.AccessibilityService
import android.app.AlertDialog
import android.content.Intent
import android.os.Bundle
import android.view.WindowManager
import android.view.accessibility.AccessibilityEvent
import android.view.accessibility.AccessibilityNodeInfo
import android.widget.Toast
import kotlinx.coroutines.*
import kotlin.coroutines.resume

class PhoneAgentService : AccessibilityService() {

    companion object {
        var instance: PhoneAgentService? = null
        private const val MAX_STEPS = 15
    }

    private val scope = CoroutineScope(Dispatchers.Main + SupervisorJob())
    private var job: Job? = null

    override fun onServiceConnected() { instance = this }
    override fun onAccessibilityEvent(event: AccessibilityEvent?) {}
    override fun onInterrupt() {}
    override fun onDestroy() { instance = null; scope.cancel(); super.onDestroy() }

    fun stopTask() { job?.cancel() }

    fun runTask(task: String, apiKey: String) {
        job?.cancel()
        job = scope.launch {
            val log = mutableListOf<String>()
            try {
                repeat(MAX_STEPS) { step ->
                    val screen = withContext(Dispatchers.Default) { dumpScreen() }
                    val prompt = "Task: $task\nDone so far: ${log.joinToString(" | ").ifEmpty { "nothing" }}\n" +
                            "Current screen:\n$screen"
                    val a = withContext(Dispatchers.IO) { ClaudeClient.nextAction(apiKey, prompt) }

                    val action = a.optString("action")
                    val target = a.optString("target")
                    val reason = a.optString("reason")

                    if (action == "done") { toast(reason); return@launch }

                    val ok = confirm("Step ${step + 1}: $action ${target}\n\n$reason")
                    if (!ok) { toast("Roka gaya"); return@launch }

                    val success = perform(action, target)
                    log += "$action $target -> ${if (success) "ok" else "failed"}"
                    delay(1200)
                }
                toast("Step limit pura ho gaya")
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                toast("Error: ${e.message}")
            }
        }
    }

    private fun perform(action: String, target: String): Boolean = when (action) {
        "open_app" -> openApp(target)
        "tap" -> tapText(target)
        "type" -> typeText(target)
        "scroll" -> scroll(target)
        "back" -> performGlobalAction(GLOBAL_ACTION_BACK)
        "home" -> performGlobalAction(GLOBAL_ACTION_HOME)
        else -> false
    }

    private fun openApp(name: String): Boolean {
        val pm = packageManager
        val intent = Intent(Intent.ACTION_MAIN).addCategory(Intent.CATEGORY_LAUNCHER)
        val match = pm.queryIntentActivities(intent, 0).firstOrNull {
            it.loadLabel(pm).toString().equals(name, ignoreCase = true)
        } ?: pm.queryIntentActivities(intent, 0).firstOrNull {
            it.loadLabel(pm).toString().contains(name, ignoreCase = true)
        } ?: return false
        val launch = pm.getLaunchIntentForPackage(match.activityInfo.packageName) ?: return false
        launch.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
        startActivity(launch)
        return true
    }

    private fun tapText(text: String): Boolean {
        val root = rootInActiveWindow ?: return false
        val nodes = root.findAccessibilityNodeInfosByText(text)
        for (n in nodes) {
            var cur: AccessibilityNodeInfo? = n
            while (cur != null && !cur.isClickable) cur = cur.parent
            if (cur != null && cur.performAction(AccessibilityNodeInfo.ACTION_CLICK)) return true
        }
        return false
    }

    private fun typeText(text: String): Boolean {
        val root = rootInActiveWindow ?: return false
        val field = root.findFocus(AccessibilityNodeInfo.FOCUS_INPUT)
            ?: findFirst(root) { it.isEditable && !it.isPassword } ?: return false
        if (field.isPassword) return false
        val args = Bundle().apply {
            putCharSequence(AccessibilityNodeInfo.ACTION_ARGUMENT_SET_TEXT_CHARSEQUENCE, text)
        }
        return field.performAction(AccessibilityNodeInfo.ACTION_SET_TEXT, args)
    }

    private fun scroll(dir: String): Boolean {
        val root = rootInActiveWindow ?: return false
        val node = findFirst(root) { it.isScrollable } ?: return false
        val act = if (dir == "up") AccessibilityNodeInfo.ACTION_SCROLL_BACKWARD
                  else AccessibilityNodeInfo.ACTION_SCROLL_FORWARD
        return node.performAction(act)
    }

    private fun findFirst(n: AccessibilityNodeInfo, pred: (AccessibilityNodeInfo) -> Boolean): AccessibilityNodeInfo? {
        if (pred(n)) return n
        for (i in 0 until n.childCount) {
            val c = n.getChild(i) ?: continue
            findFirst(c, pred)?.let { return it }
        }
        return null
    }

    private fun dumpScreen(): String {
        val root = rootInActiveWindow ?: return "(screen unavailable)"
        val sb = StringBuilder()
        var count = 0
        fun walk(n: AccessibilityNodeInfo) {
            if (count >= 150) return
            if (!n.isPassword) {
                val label = (n.text ?: n.contentDescription)?.toString()?.take(80)
                if (!label.isNullOrBlank()) {
                    val kind = when {
                        n.isEditable -> "input"
                        n.isClickable -> "button"
                        else -> "text"
                    }
                    sb.append("[$kind] $label\n"); count++
                }
            }
            for (i in 0 until n.childCount) n.getChild(i)?.let { walk(it) }
        }
        walk(root)
        return "package=${root.packageName}\n$sb"
    }

    private suspend fun confirm(message: String): Boolean = suspendCancellableCoroutine { cont ->
        val dialog = AlertDialog.Builder(this, android.R.style.Theme_DeviceDefault_Dialog_Alert)
            .setTitle("Phone Agent permission")
            .setMessage(message)
            .setCancelable(false)
            .setPositiveButton("Allow") { _, _ -> if (cont.isActive) cont.resume(true) }
            .setNegativeButton("Stop") { _, _ -> if (cont.isActive) cont.resume(false) }
            .create()
        dialog.window?.setType(WindowManager.LayoutParams.TYPE_ACCESSIBILITY_OVERLAY)
        dialog.show()
        cont.invokeOnCancellation { dialog.dismiss() }
    }

    private fun toast(msg: String) = Toast.makeText(this, msg, Toast.LENGTH_LONG).show()
}
