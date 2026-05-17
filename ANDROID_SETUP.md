# Virasat-Namma Guide: Android Setup Guide (Kotlin)

This document provides the high-level architecture and key code components to rebuild the **Virasat-Namma Guide** as a native Android application using Kotlin and Android Studio.

## 1. Project Dependencies (build.gradle)

```kotlin
dependencies {
    // UI & Navigation
    implementation("androidx.navigation:navigation-fragment-ktx:2.7.7")
    implementation("androidx.navigation:navigation-ui-ktx:2.7.7")
    implementation("com.google.android.material:material:1.11.0")

    // Firebase
    implementation(platform("com.google.firebase:firebase-bom:32.7.2"))
    implementation("com.google.firebase:firebase-auth-ktx")
    implementation("com.google.firebase:firebase-firestore-ktx")

    // Room Database
    val room_version = "2.6.1"
    implementation("androidx.room:room-runtime:$room_version")
    kapt("androidx.room:room-compiler:$room_version")
    implementation("androidx.room:room-ktx:$room_version")

    // QR Scanning (Google ML Kit)
    implementation("com.google.mlkit:barcode-scanning:17.2.0")
    
    // Lifecycle & MVVM
    implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:2.7.0")
    implementation("androidx.lifecycle:lifecycle-livedata-ktx:2.7.0")
}
```

## 2. Data Model (HeritageSite.kt)

```kotlin
@Entity(tableName = "visit_history")
data class VisitHistory(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val siteId: String,
    val timestamp: Long = System.currentTimeMillis()
)

data class HeritageSite(
    val id: String,
    val name: String,
    val description: String,
    val architecture: String,
    val legends: String,
    val imageUrl: String,
    val audioUrl: String
)
```

## 3. QR Scanner Implementation (ScannerActivity.kt)

```kotlin
class ScannerActivity : AppCompatActivity() {
    private lateinit var barcodeScanner: BarcodeScanner

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // Initialize ML Kit
        barcodeScanner = BarcodeScanning.getClient()
        
        // Connect to CameraX and process frames...
    }

    private fun processImage(image: InputImage) {
        barcodeScanner.process(image)
            .addOnSuccessListener { barcodes ->
                for (barcode in barcodes) {
                    val rawValue = barcode.rawValue
                    if (rawValue != null && rawValue.startsWith("SITE_")) {
                        val intent = Intent(this, SiteDetailActivity::class.java)
                        intent.putExtra("SITE_ID", rawValue)
                        startActivity(intent)
                        finish()
                    }
                }
            }
    }
}
```

## 4. Audio Guide (AudioPlayer.kt)

```kotlin
class AudioService : Service() {
    private var mediaPlayer: MediaPlayer? = null

    fun playAudio(url: String) {
        mediaPlayer?.release()
        mediaPlayer = MediaPlayer().apply {
            setDataSource(url)
            prepareAsync()
            setOnPreparedListener { start() }
        }
    }

    fun stopAudio() {
        mediaPlayer?.stop()
    }
}
```

## 5. Repository Pattern

```kotlin
class HeritageRepository(private val visitDao: VisitDao) {
    val allVisits: Flow<List<VisitHistory>> = visitDao.getAllVisits()

    suspend fun checkIn(siteId: String) {
        visitDao.insert(VisitHistory(siteId = siteId))
    }
}
```

## 6. Multi-Language Support
Create `res/values/strings.xml` (English) and `res/values-kn/strings.xml` (Kannada) to handle localization automatically based on system settings or in-app locale configuration.

---
**Note:** The web implementation provided in this preview replicates all these features (Firebase Auth, Firestore storage, QR Scanning via Browsers, Audio via Howler.js, and Mobile-first UI). Use this web app as a "Progressive Web App" (PWA) for a cross-platform experience!
