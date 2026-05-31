# CHAPTER 5
# IMPLEMENTATION

## 5.1 KOTLIN PROGRAMMING LANGUAGE

Kotlin is a modern, statically-typed programming language that runs on the Java Virtual Machine (JVM) and is fully interoperable with Java. It was developed by JetBrains and officially supported by Google for Android development since 2017.

### 5.1.1 Why Kotlin for Android?

- **Concise Syntax**: Reduces boilerplate code significantly
- **Null Safety**: Built-in null safety prevents NullPointerExceptions
- **Coroutines**: Simplified asynchronous programming
- **Extension Functions**: Add functionality to existing classes
- **Data Classes**: Automatic generation of equals(), hashCode(), toString()
- **Smart Casts**: Automatic type casting after type checks
- **Interoperability**: Seamless integration with Java libraries

---

## 5.2 HISTORY OF KOTLIN

- **2011**: JetBrains started developing Kotlin
- **2012**: Open-sourced under Apache 2.0 license
- **2016**: Kotlin 1.0 released
- **2017**: Google announced first-class support for Android
- **2019**: Google announced Kotlin-first approach for Android
- **2021**: Kotlin 1.5 with significant performance improvements
- **2023**: Kotlin 1.8+ with enhanced language features

---

## 5.3 IMPORTANCE OF KOTLIN

1. **Official Android Language**: Recommended by Google
2. **Industry Adoption**: Used by major companies (Google, Netflix, Uber, Pinterest)
3. **Developer Productivity**: Faster development with less code
4. **Safety**: Reduces runtime crashes with null safety
5. **Modern Features**: Supports functional and object-oriented programming
6. **Growing Ecosystem**: Rich library support and active community

---

## 5.4 FEATURES OF KOTLIN

### 5.4.1 Null Safety
```kotlin
// Nullable types
var name: String? = null  // Can be null
var age: Int = 25         // Cannot be null

// Safe call operator
val length = name?.length

// Elvis operator
val displayName = name ?: "Unknown"

// Not-null assertion
val upperName = name!!.toUpperCase()
```

### 5.4.2 Data Classes
```kotlin
data class User(
    val id: Int,
    val name: String,
    val email: String
)
// Automatically generates: equals(), hashCode(), toString(), copy()
```

### 5.4.3 Extension Functions
```kotlin
fun String.isValidEmail(): Boolean {
    return this.contains("@") && this.contains(".")
}

// Usage
val email = "user@example.com"
if (email.isValidEmail()) {
    // Valid email
}
```

### 5.4.4 Coroutines
```kotlin
lifecycleScope.launch {
    val result = withContext(Dispatchers.IO) {
        // Background work
        fetchDataFromAPI()
    }
    // Update UI with result
    updateUI(result)
}
```

### 5.4.5 Lambda Expressions
```kotlin
val numbers = listOf(1, 2, 3, 4, 5)
val doubled = numbers.map { it * 2 }
val evens = numbers.filter { it % 2 == 0 }
```

---

## 5.5 ANDROID DEVELOPMENT LIBRARIES

### 5.5.1 Core Libraries

**AndroidX Core KTX**
- Kotlin extensions for Android framework
- Simplified API access
- Concise code

**Material Components**
- Modern UI components
- Material Design 3 support
- Theming and styling

**ConstraintLayout**
- Flexible layout system
- Performance optimized
- Responsive design

### 5.5.2 Architecture Components

**ViewModel**
```kotlin
class AIChatViewModel : ViewModel() {
    private val _reply = MutableStateFlow("")
    val reply = _reply.asStateFlow()
    
    fun askAI(userText: String) {
        viewModelScope.launch {
            // API call
        }
    }
}
```

**LiveData / StateFlow**
```kotlin
// In ViewModel
private val _data = MutableLiveData<String>()
val data: LiveData<String> = _data

// In Activity
viewModel.data.observe(this) { value ->
    // Update UI
}
```

**Room Database**
```kotlin
@Entity(tableName = "history")
data class HistoryEntity(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val type: String,
    val inputText: String?,
    val outputText: String?,
    val timestamp: Long = System.currentTimeMillis()
)

@Dao
interface HistoryDao {
    @Query("SELECT * FROM history ORDER BY timestamp DESC")
    fun getAllHistory(): Flow<List<HistoryEntity>>
    
    @Insert
    suspend fun insert(history: HistoryEntity): Long
    
    @Delete
    suspend fun delete(history: HistoryEntity)
}
```

### 5.5.3 ML Kit

**Translation API**
```kotlin
val options = TranslatorOptions.Builder()
    .setSourceLanguage("en")
    .setTargetLanguage("es")
    .build()
    
val translator = Translation.getClient(options)

translator.downloadModelIfNeeded()
    .addOnSuccessListener {
        translator.translate(text)
            .addOnSuccessListener { translatedText ->
                // Use translated text
            }
    }
```

**Text Recognition (OCR)**
```kotlin
val recognizer = TextRecognition.getClient(TextRecognizerOptions.DEFAULT_OPTIONS)

recognizer.process(image)
    .addOnSuccessListener { visionText ->
        val text = visionText.text
        // Use extracted text
    }
```

### 5.5.4 Networking

**Retrofit**
```kotlin
interface GroqApiService {
    @POST("chat/completions")
    suspend fun chat(@Body request: GroqRequest): GroqResponse
}

object GroqClient {
    private const val BASE_URL = "https://api.groq.com/openai/v1/"
    
    val api: GroqApiService by lazy {
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(GroqApiService::class.java)
    }
}
```

### 5.5.5 Firebase

**Authentication**
```kotlin
val auth = FirebaseAuth.getInstance()

auth.signInWithEmailAndPassword(email, password)
    .addOnSuccessListener { result ->
        // User signed in
    }
    .addOnFailureListener { exception ->
        // Handle error
    }
```

**Firestore**
```kotlin
val db = FirebaseFirestore.getInstance()

db.collection("users")
    .document(userId)
    .set(userData)
    .addOnSuccessListener {
        // Data saved
    }
```

---

## 5.6 KEY MODULES IMPLEMENTATION

### 5.6.1 Translation Module

**Chat Translation Activity**

```kotlin
class ChatTranslateActivity : BaseActivity(), TextToSpeech.OnInitListener {
    
    private lateinit var binding: ActivityChatTranslateBinding
    private lateinit var mlKitTranslator: MLKitTranslator
    private lateinit var tts: TextToSpeech
    private lateinit var historyRepository: HistoryRepository
    
    private var sourceLanguage = "en"
    private var targetLanguage = "es"
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityChatTranslateBinding.inflate(layoutInflater)
        setContentView(binding.root)
        
        // Initialize TTS
        tts = TextToSpeech(this, this)
        
        // Initialize database
        val appDatabase = AppDatabase.getDatabase(applicationContext)
        historyRepository = HistoryRepository(
            appDatabase.historyDao(), 
            appDatabase.userDao()
        )
        
        // Setup UI listeners
        setupListeners()
        
        // Initialize translator
        updateTranslator()
    }
    
    private fun setupListeners() {
        binding.translateButton.setOnClickListener {
            val text = binding.inputText.text.toString()
            if (text.isNotEmpty()) {
                if (isNetworkAvailable()) {
                    mlKitTranslator.translate(text)
                } else {
                    Toast.makeText(
                        this, 
                        "No internet connection", 
                        Toast.LENGTH_SHORT
                    ).show()
                }
            }
        }
        
        binding.sourceLangButton.setOnClickListener {
            showLanguageSelectionDialog(true)
        }
        
        binding.targetLangButton.setOnClickListener {
            showLanguageSelectionDialog(false)
        }
        
        binding.swapButton.setOnClickListener {
            swapLanguages()
        }
        
        binding.listenButton.setOnClickListener {
            setTtsLanguage(targetLanguage)
            speak(binding.outputText.text.toString())
        }
        
        binding.copyButton.setOnClickListener {
            copyToClipboard(binding.outputText.text.toString())
        }
        
        binding.saveButton.setOnClickListener {
            saveTranslation()
        }
    }
    
    private fun updateTranslator() {
        binding.translateButton.isEnabled = false
        
        val options = TranslatorOptions.Builder()
            .setSourceLanguage(sourceLanguage)
            .setTargetLanguage(targetLanguage)
            .build()
            
        val translator = Translation.getClient(options)
        
        translator.downloadModelIfNeeded()
            .addOnSuccessListener {
                mlKitTranslator = MLKitTranslator(
                    sourceLanguage,
                    targetLanguage,
                    onSuccess = { translatedText ->
                        binding.outputText.text = translatedText
                        saveToHistory(translatedText)
                    },
                    onFailure = { exception ->
                        Toast.makeText(
                            this, 
                            "Error: ${exception.message}", 
                            Toast.LENGTH_SHORT
                        ).show()
                    }
                )
                binding.translateButton.isEnabled = true
            }
            .addOnFailureListener { e ->
                Toast.makeText(
                    this, 
                    "Failed to download language model", 
                    Toast.LENGTH_LONG
                ).show()
            }
    }
    
    private fun saveToHistory(translatedText: String) {
        lifecycleScope.launch {
            historyRepository.insertHistory(
                HistoryEntity(
                    type = "translation",
                    inputText = binding.inputText.text.toString(),
                    outputText = translatedText
                )
            )
        }
    }
    
    private fun saveTranslation() {
        val input = binding.inputText.text.toString()
        val output = binding.outputText.text.toString()
        
        if (input.isNotEmpty() && output.isNotEmpty()) {
            lifecycleScope.launch {
                savedRepository.insertSaved(
                    SavedEntity(
                        inputText = input,
                        outputText = output,
                        sourceLang = Locale.forLanguageTag(sourceLanguage).displayName,
                        targetLang = Locale.forLanguageTag(targetLanguage).displayName
                    )
                )
                Toast.makeText(
                    this@ChatTranslateActivity, 
                    "Translation saved", 
                    Toast.LENGTH_SHORT
                ).show()
            }
        }
    }
    
    private fun speak(text: String) {
        tts.speak(text, TextToSpeech.QUEUE_FLUSH, null, "")
    }
    
    private fun copyToClipboard(text: String) {
        val clipboard = getSystemService(Context.CLIPBOARD_SERVICE) as ClipboardManager
        val clip = ClipData.newPlainText("Translated Text", text)
        clipboard.setPrimaryClip(clip)
        Toast.makeText(this, "Copied to clipboard", Toast.LENGTH_SHORT).show()
    }
    
    override fun onDestroy() {
        super.onDestroy()
        if(::mlKitTranslator.isInitialized) {
            mlKitTranslator.close()
        }
        tts.stop()
        tts.shutdown()
    }
}
```

**MLKit Translator Wrapper**

```kotlin
class MLKitTranslator(
    private val sourceLang: String,
    private val targetLang: String,
    private val onSuccess: (String) -> Unit,
    private val onFailure: (Exception) -> Unit
) {
    private val translator: Translator
    
    init {
        val options = TranslatorOptions.Builder()
            .setSourceLanguage(sourceLang)
            .setTargetLanguage(targetLang)
            .build()
        translator = Translation.getClient(options)
    }
    
    fun translate(text: String) {
        translator.translate(text)
            .addOnSuccessListener { translatedText ->
                onSuccess(translatedText)
            }
            .addOnFailureListener { exception ->
                onFailure(exception)
            }
    }
    
    fun close() {
        translator.close()
    }
}
```

---

### 5.6.2 AI Chat Module

**AI Chat ViewModel**

```kotlin
class AIChatViewModel : ViewModel() {
    
    private val _reply = MutableStateFlow("")
    val reply = _reply.asStateFlow()
    
    private val conversationHistory = mutableListOf<Message>()
    
    init {
        // Initialize with system prompt
        conversationHistory.add(
            Message(
                "system", 
                "You are a helpful, intelligent, and accurate AI assistant. " +
                "Answer questions in a natural, conversational, and human-like manner."
            )
        )
    }
    
    fun askAI(userText: String) {
        viewModelScope.launch {
            try {
                // Add user message to history
                conversationHistory.add(Message("user", userText))
                
                val request = GroqRequest(
                    model = "llama-3.3-70b-versatile",
                    messages = conversationHistory.toList()
                )
                
                val response = GroqClient.api.chat(request)
                
                if (response.choices.isNotEmpty()) {
                    val aiContent = response.choices[0].message.content
                    _reply.value = aiContent
                    
                    // Add AI response to history
                    conversationHistory.add(Message("assistant", aiContent))
                } else {
                    _reply.value = "Error: No response from AI."
                }
            } catch (e: Exception) {
                _reply.value = "Error: ${e.message}"
            }
        }
    }
    
    fun getChatStateJson(messages: List<ChatMessage>): String {
        val jsonArray = JSONArray()
        messages.forEach { msg ->
            val obj = JSONObject()
            obj.put("text", msg.text)
            obj.put("isUser", msg.isUser)
            jsonArray.put(obj)
        }
        return jsonArray.toString()
    }
    
    fun restoreChatState(jsonString: String): List<ChatMessage> {
        val messages = mutableListOf<ChatMessage>()
        conversationHistory.clear()
        conversationHistory.add(
            Message(
                "system", 
                "You are a helpful AI assistant."
            )
        )
        
        try {
            val jsonArray = JSONArray(jsonString)
            for (i in 0 until jsonArray.length()) {
                val obj = jsonArray.getJSONObject(i)
                val text = obj.getString("text")
                val isUser = obj.getBoolean("isUser")
                
                messages.add(ChatMessage(text, isUser))
                
                val role = if (isUser) "user" else "assistant"
                conversationHistory.add(Message(role, text))
            }
        } catch (e: Exception) {
            // Ignore malformed json
        }
        return messages
    }
}
```

**Groq API Service**

```kotlin
data class Message(
    val role: String,
    val content: String
)

data class GroqRequest(
    val model: String,
    val messages: List<Message>
)

data class GroqResponse(
    val choices: List<Choice>
)

data class Choice(
    val message: Message
)

interface GroqApiService {
    @POST("chat/completions")
    suspend fun chat(@Body request: GroqRequest): GroqResponse
}

object GroqClient {
    private const val BASE_URL = "https://api.groq.com/openai/v1/"
    
    val api: GroqApiService by lazy {
        val okHttpClient = OkHttpClient.Builder()
            .addInterceptor { chain ->
                val request = chain.request().newBuilder()
                    .addHeader("Authorization", "Bearer ${BuildConfig.AI_API_KEY}")
                    .addHeader("Content-Type", "application/json")
                    .build()
                chain.proceed(request)
            }
            .build()
        
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .client(okHttpClient)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(GroqApiService::class.java)
    }
}
```

---

### 5.6.3 AI Summarizer Module

**AI Summarizer Activity**

```kotlin
class AISummarizerActivity : BaseActivity() {
    
    private lateinit var binding: ActivityAiSummarizerBinding
    private val viewModel: AISummarizerViewModel by viewModels()
    private lateinit var repository: HistoryRepository
    
    private val filePickerLauncher = registerForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) {
        if (it.resultCode == RESULT_OK) {
            it.data?.data?.let { uri ->
                extractTextFromPdf(uri)
            }
        }
    }
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        // Initialize PDFBox
        PDFBoxResourceLoader.init(applicationContext)
        
        binding = ActivityAiSummarizerBinding.inflate(layoutInflater)
        setContentView(binding.root)
        
        setupListeners()
        observeEvents()
    }
    
    private fun setupListeners() {
        binding.addFileBtn.setOnClickListener {
            openFilePicker()
        }
        
        binding.summarizeBtn.setOnClickListener {
            handleAction { text -> viewModel.summarize(text) }
        }
        
        binding.flashcardsBtn.setOnClickListener {
            handleAction { text -> viewModel.generateFlashcards(text) }
        }
        
        binding.quizBtn.setOnClickListener {
            handleAction { text -> viewModel.generateQuiz(text) }
        }
        
        binding.questionsBtn.setOnClickListener {
            handleAction { text -> viewModel.generateImportantQuestions(text) }
        }
    }
    
    private fun extractTextFromPdf(uri: Uri) {
        binding.loadingProgressBar.visibility = View.VISIBLE
        
        lifecycleScope.launch(Dispatchers.IO) {
            try {
                // Copy to temp file for memory-efficient processing
                val tempFile = File(cacheDir, "temp_upload.pdf")
                contentResolver.openInputStream(uri)?.use { input ->
                    tempFile.outputStream().use { output ->
                        input.copyTo(output)
                    }
                }
                
                // Load PDF with temp file storage
                val document = PDDocument.load(
                    tempFile, 
                    MemoryUsageSetting.setupTempFileOnly()
                )
                
                val textStripper = PDFTextStripper()
                textStripper.sortByPosition = true
                
                val text = textStripper.getText(document)
                document.close()
                tempFile.delete()
                
                withContext(Dispatchers.Main) {
                    if (text.length > 500000) {
                        Toast.makeText(
                            this@AISummarizerActivity,
                            "PDF is very long. Processing may take time.",
                            Toast.LENGTH_LONG
                        ).show()
                    }
                    binding.inputNotes.setText(text)
                }
            } catch (e: Exception) {
                withContext(Dispatchers.Main) {
                    Toast.makeText(
                        this@AISummarizerActivity,
                        "Error reading PDF: ${e.message}",
                        Toast.LENGTH_LONG
                    ).show()
                }
            } finally {
                withContext(Dispatchers.Main) {
                    binding.loadingProgressBar.visibility = View.GONE
                }
            }
        }
    }
    
    private fun handleAction(action: (String) -> Unit) {
        val textToProcess = binding.inputNotes.text.toString()
        if (textToProcess.isNotBlank()) {
            if (isNetworkAvailable()) {
                action(textToProcess)
            } else {
                Toast.makeText(
                    this, 
                    "No internet connection", 
                    Toast.LENGTH_SHORT
                ).show()
            }
        } else {
            Toast.makeText(
                this, 
                "Please select a PDF or enter text", 
                Toast.LENGTH_SHORT
            ).show()
        }
    }
}
```

**AI Summarizer ViewModel**

```kotlin
class AISummarizerViewModel : ViewModel() {
    
    private val _events = MutableSharedFlow<SummarizerEvent>()
    val events = _events.asSharedFlow()
    
    private var inputText = ""
    
    fun updateInputText(text: String) {
        inputText = text
    }
    
    fun summarize(text: String) {
        viewModelScope.launch {
            _events.emit(SummarizerEvent.Loading)
            try {
                val request = GroqRequest(
                    model = "llama-3.3-70b-versatile",
                    messages = listOf(
                        Message(
                            "system",
                            "You are a helpful assistant that summarizes text concisely."
                        ),
                        Message(
                            "user",
                            "Please summarize the following text:\n\n$text"
                        )
                    )
                )
                
                val response = GroqClient.api.chat(request)
                val summary = response.choices.firstOrNull()?.message?.content
                    ?: "No summary generated"
                
                _events.emit(SummarizerEvent.ShowSummary(summary))
            } catch (e: Exception) {
                _events.emit(SummarizerEvent.Error(e.message ?: "Unknown error"))
            }
        }
    }
    
    fun generateFlashcards(text: String) {
        viewModelScope.launch {
            _events.emit(SummarizerEvent.Loading)
            try {
                val request = GroqRequest(
                    model = "llama-3.3-70b-versatile",
                    messages = listOf(
                        Message(
                            "system",
                            "Generate flashcards in JSON format: " +
                            "[{\"question\":\"...\",\"answer\":\"...\"}]"
                        ),
                        Message("user", text)
                    )
                )
                
                val response = GroqClient.api.chat(request)
                val json = response.choices.firstOrNull()?.message?.content ?: "[]"
                
                _events.emit(SummarizerEvent.ShowFlashcards(json))
            } catch (e: Exception) {
                _events.emit(SummarizerEvent.Error(e.message ?: "Unknown error"))
            }
        }
    }
    
    fun generateQuiz(text: String) {
        viewModelScope.launch {
            _events.emit(SummarizerEvent.Loading)
            try {
                val request = GroqRequest(
                    model = "llama-3.3-70b-versatile",
                    messages = listOf(
                        Message(
                            "system",
                            "Generate a quiz in JSON format: " +
                            "[{\"question\":\"...\",\"options\":[...],\"answer\":0}]"
                        ),
                        Message("user", text)
                    )
                )
                
                val response = GroqClient.api.chat(request)
                val json = response.choices.firstOrNull()?.message?.content ?: "[]"
                
                _events.emit(SummarizerEvent.ShowQuiz(json))
            } catch (e: Exception) {
                _events.emit(SummarizerEvent.Error(e.message ?: "Unknown error"))
            }
        }
    }
}

sealed class SummarizerEvent {
    object Loading : SummarizerEvent()
    data class ShowSummary(val text: String) : SummarizerEvent()
    data class ShowFlashcards(val json: String) : SummarizerEvent()
    data class ShowQuiz(val json: String) : SummarizerEvent()
    data class ShowImportantQuestions(val text: String) : SummarizerEvent()
    data class Error(val message: String) : SummarizerEvent()
}
```

---

### 5.6.4 Email Service Module

**Email OTP Service**

```kotlin
object EmailService {
    
    private const val SENDER_EMAIL = "edulingotranslationeducation@gmail.com"
    private const val SENDER_PASSWORD = "yqtt syrc aphy orml"  // App Password
    
    suspend fun sendOtpEmail(recipientEmail: String, otp: String): Boolean {
        return withContext(Dispatchers.IO) {
            try {
                val props = Properties().apply {
                    put("mail.smtp.auth", "true")
                    put("mail.smtp.starttls.enable", "true")
                    put("mail.smtp.host", "smtp.gmail.com")
                    put("mail.smtp.port", "587")
                    put("mail.smtp.ssl.trust", "smtp.gmail.com")
                }
                
                val session = Session.getInstance(props, object : Authenticator() {
                    override fun getPasswordAuthentication(): PasswordAuthentication {
                        return PasswordAuthentication(SENDER_EMAIL, SENDER_PASSWORD)
                    }
                })
                
                val message = MimeMessage(session).apply {
                    setFrom(InternetAddress(SENDER_EMAIL))
                    setRecipients(
                        Message.RecipientType.TO, 
                        InternetAddress.parse(recipientEmail)
                    )
                    subject = "Your Verification Code - EduLingo"
                    setText(
                        "Your verification code is: $otp\n\n" +
                        "Please enter this code in the app to verify your identity."
                    )
                }
                
                Transport.send(message)
                true
            } catch (e: Exception) {
                Log.e("EmailService", "Failed to send email: ${e.message}")
                false
            }
        }
    }
}
```

---

### 5.6.5 Database Module

**Room Database Setup**

```kotlin
@Database(
    entities = [
        HistoryEntity::class,
        SavedEntity::class,
        UserEntity::class
    ],
    version = 1,
    exportSchema = false
)
abstract class AppDatabase : RoomDatabase() {
    abstract fun historyDao(): HistoryDao
    abstract fun savedDao(): SavedDao
    abstract fun userDao(): UserDao
    
    companion object {
        @Volatile
        private var INSTANCE: AppDatabase? = null
        
        fun getDatabase(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "translator_database"
                ).build()
                INSTANCE = instance
                instance
            }
        }
    }
}
```

**History Entity and DAO**

```kotlin
@Entity(tableName = "history")
data class HistoryEntity(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val type: String,  // "translation", "ai_chat", "ai_summarizer", etc.
    val inputText: String?,
    val outputText: String?,
    val workspaceData: String? = null,  // JSON for workspace restoration
    val timestamp: Long = System.currentTimeMillis()
)

@Dao
interface HistoryDao {
    @Query("SELECT * FROM history ORDER BY timestamp DESC")
    fun getAllHistory(): Flow<List<HistoryEntity>>
    
    @Query("SELECT * FROM history WHERE id = :id")
    suspend fun getHistoryById(id: Int): HistoryEntity?
    
    @Insert
    suspend fun insert(history: HistoryEntity): Long
    
    @Update
    suspend fun update(history: HistoryEntity)
    
    @Delete
    suspend fun delete(history: HistoryEntity)
    
    @Query("DELETE FROM history")
    suspend fun deleteAll()
}
```

---

## 5.7 KEY IMPLEMENTATION HIGHLIGHTS

### 5.7.1 MVVM Architecture Implementation

The app follows MVVM pattern strictly:
- **Model**: Entities, DAOs, Repositories
- **View**: Activities, Fragments, XML Layouts
- **ViewModel**: Business logic, state management

### 5.7.2 Coroutines for Asynchronous Operations

All network calls and database operations use Kotlin Coroutines:
```kotlin
lifecycleScope.launch {
    val result = withContext(Dispatchers.IO) {
        // Background work
    }
    // Update UI
}
```

### 5.7.3 Dependency Injection

Manual dependency injection through constructors and factories:
```kotlin
class HistoryRepository(
    private val historyDao: HistoryDao,
    private val userDao: UserDao
) {
    // Repository methods
}
```

### 5.7.4 Error Handling

Comprehensive error handling with try-catch and fallbacks:
```kotlin
try {
    val response = api.chat(request)
    // Handle success
} catch (e: Exception) {
    // Handle error
    Log.e(TAG, "Error: ${e.message}")
}
```

### 5.7.5 Resource Management

Proper cleanup in lifecycle methods:
```kotlin
override fun onDestroy() {
    super.onDestroy()
    translator.close()
    tts.shutdown()
}
```

---

