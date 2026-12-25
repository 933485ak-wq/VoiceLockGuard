package com.arvind.voicelockguard

import android.Manifest
import android.app.admin.DevicePolicyManager
import android.content.ComponentName
import android.content.Context
import android.content.Intent
import android.content.pm.PackageManager
import android.graphics.Color
import android.os.Build
import android.os.Bundle
import android.view.Gravity
import android.widget.Button
import android.widget.LinearLayout
import android.widget.TextView
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import androidx.core.app.ActivityCompat
import androidx.core.content.ContextCompat

class MainActivity : AppCompatActivity() {

    private lateinit var dpm: DevicePolicyManager
    private lateinit var adminComponent: ComponentName

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        dpm = getSystemService(Context.DEVICE_POLICY_SERVICE) as DevicePolicyManager
        adminComponent = ComponentName(this, LockAdminReceiver::class.java)

        val layout = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER
            setPadding(50, 50, 50, 50)
            setBackgroundColor(Color.parseColor("#121212"))
        }

        val title = TextView(this).apply {
            text = "🛡️ Voice Lock Guard"
            textSize = 26f
            setTextColor(Color.WHITE)
            gravity = Gravity.CENTER
        }

        val subtitle = TextView(this).apply {
            text = "\nकमांड्स:\n• 'लॉक माय फोन'\n• 'लॉक हो जाओ'\n• 'बंद हो जाओ'\n"
            textSize = 16f
            setTextColor(Color.LTGRAY)
            gravity = Gravity.CENTER
        }

        val btnAdmin = Button(this).apply {
            text = "1. स्क्रीन लॉक परमिशन दें (Admin)"
            setOnClickListener {
                val intent = Intent(DevicePolicyManager.ACTION_ADD_DEVICE_ADMIN).apply {
                    putExtra(DevicePolicyManager.EXTRA_DEVICE_ADMIN, adminComponent)
                    putExtra(DevicePolicyManager.EXTRA_ADD_EXPLANATION, "आवाज़ से फोन लॉक करने के लिए यह परमिशन ज़रूरी है।")
                }
                startActivity(intent)
            }
        }

        val btnMic = Button(this).apply {
            text = "2. माइक और नोटिफिकेशन परमिशन दें"
            setOnClickListener {
                val perms = mutableListOf(Manifest.permission.RECORD_AUDIO)
                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
                    perms.add(Manifest.permission.POST_NOTIFICATIONS)
                }
                ActivityCompat.requestPermissions(this@MainActivity, perms.toTypedArray(), 101)
            }
        }

        val btnStart = Button(this).apply {
            text = "▶️ गार्ड चालू करें (START)"
            setBackgroundColor(Color.parseColor("#2E7D32"))
            setTextColor(Color.WHITE)
            setOnClickListener {
                if (!dpm.isAdminActive(adminComponent)) {
                    Toast.makeText(this@MainActivity, "पहले बटन 1 दबाकर Admin परमिशन दें!", Toast.LENGTH_LONG).show()
                    return@setOnClickListener
                }
                if (ContextCompat.checkSelfPermission(this@MainActivity, Manifest.permission.RECORD_AUDIO) != PackageManager.PERMISSION_GRANTED) {
                    Toast.makeText(this@MainActivity, "पहले बटन 2 दबाकर माइक परमिशन दें!", Toast.LENGTH_LONG).show()
                    return@setOnClickListener
                }
                val serviceIntent = Intent(this@MainActivity, VoiceLockService::class.java)
                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
                    startForegroundService(serviceIntent)
                } else {
                    startService(serviceIntent)
                }
                Toast.makeText(this@MainActivity, "Voice Lock Guard चालू हो गया!", Toast.LENGTH_SHORT).show()
            }
        }

        val btnStop = Button(this).apply {
            text = "⏹️ गार्ड बंद करें (STOP)"
            setBackgroundColor(Color.parseColor("#C62828"))
            setTextColor(Color.WHITE)
            setOnClickListener {
                stopService(Intent(this@MainActivity, VoiceLockService::class.java))
                Toast.makeText(this@MainActivity, "गार्ड बंद कर दिया गया।", Toast.LENGTH_SHORT).show()
            }
        }

        layout.addView(title)
        layout.addView(subtitle)
        layout.addView(btnAdmin)
        layout.addView(btnMic)
        layout.addView(btnStart)
        layout.addView(btnStop)

        setContentView(layout)
    }
}
