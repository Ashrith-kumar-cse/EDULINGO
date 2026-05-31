# CHAPTER 4
# SYSTEM DESIGN

## 4.1 UML DIAGRAMS

### 4.1.1 USE CASE DIAGRAM

The Use Case Diagram illustrates the interactions between different actors and the system functionalities.

```
┌─────────────────────────────────────────────────────────────────┐
│                  Language Translator App System                  │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                                                            │  │
│  │  • Chat Translation                                       │  │
│  │  • Voice Translation                                      │  │
│  │  • Live OCR Translation                                   │  │
│  │  • Download Language Packs                                │  │
│  │  • View Translation History                               │  │
│  │  • Save Favorite Translations                             │  │
│  │                                                            │  │
│  │  • AI Chat Assistant                                      │  │
│  │  • AI Document Summarizer                                 │  │
│  │    - Generate Summary                                     │  │
│  │    - Create Flashcards                                    │  │
│  │    - Generate Quiz                                        │  │
│  │    - Extract Important Questions                          │  │
│  │                                                            │  │
│  │  • AI Content Scanner                                     │  │
│  │    - Detect AI Content                                    │  │
│  │    - Humanize Content                                     │  │
│  │                                                            │  │
│  │  • AI Podcast Teacher                                     │  │
│  │    - Generate Podcast from Text                           │  │
│  │    - Process YouTube Videos                               │  │
│  │    - Interactive Q&A                                      │  │
│  │                                                            │  │
│  │  • User Profile Management                                │  │
│  │  • Email Verification & Cloud Sync                        │  │
│  │  • Settings & Preferences                                 │  │
│  │  • Theme Selection (Light/Dark)                           │  │
│  │  • Language Selection                                     │  │
│  │                                                            │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
         ↑                    ↑                    ↑
         │                    │                    │
    ┌────┴────┐         ┌────┴────┐         ┌────┴────┐
    │  User   │         │ Firebase │         │ Groq AI │
    │ (Actor) │         │ (System) │         │  (API)  │
    └─────────┘         └─────────┘         └─────────┘
```

**Actors:**
- **User**: Primary actor who interacts with all features
- **Firebase**: Cloud service for authentication and data sync
- **Groq AI API**: External AI service for intelligent features
- **ML Kit**: Google's on-device ML for translation and OCR

**Use Cases:**
1. Translation features (Chat, Voice, Live OCR)
2. AI-powered features (Chat, Summarizer, Scanner, Podcast)
3. User management (Profile, Authentication, Cloud Sync)
4. Customization (Settings, Theme, Language)

---

### 4.1.2 CLASS DIAGRAM

The Class Diagram shows the structure of the system's classes and their relationships.

```
┌─────────────────────────┐
│   TranslatorApplication │
│─────────────────────────│
│ - database: AppDatabase │
│─────────────────────────│
│ + onCreate()            │
└───────────┬─────────────┘
            │
            │ creates
            ↓
┌─────────────────────────────────────────────────────────────┐
│                        AppDatabase                           │
│──────────────────────────────────────────────────────────────│
│ - historyDao: HistoryDao                                    │
│ - savedItemDao: SavedItemDao                                │
│ - translationDao: TranslationDao                            │
│──────────────────────────────────────────────────────────────│
│ + getHistoryDao(): HistoryDao                               │
│ + getSavedItemDao(): SavedItemDao                           │
│ + getTranslationDao(): TranslationDao                       │
└─────────────────────────────────────────────────────────────┘
            │
            │ provides
            ↓
┌──────────────────────┐      ┌──────────────────────┐
│    HistoryEntity     │      │   SavedItemEntity    │
│──────────────────────│      │──────────────────────│
│ - id: Int            │      │ - id: Int            │
│ - type: String       │      │ - type: String       │
│ - inputText: String? │      │ - title: String      │
│ - outputText: String?│      │ - content: String    │
│ - workspaceData: Str?│      │ - timestamp: Long    │
│ - timestamp: Long    │      └──────────────────────┘
└──────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│                      BaseActivity                             │
│───────────────────────────────────────────────────────────────│
│ # onCreate(savedInstanceState: Bundle?)                      │
│ # applyTheme()                                               │
│ # applyLocale()                                              │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         │ extends
         ┌───────────────┼───────────────┬──────────────┐
         │               │               │              │
         ↓               ↓               ↓              ↓
┌─────────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ MainMenuActivity│ │AIChatActivity│ │ChatTranslate │ │VoiceTranslate│
│─────────────────│ │──────────────│ │Activity      │ │Activity      │
│ - binding       │ │ - viewModel  │ │──────────────│ │──────────────│
│─────────────────│ │ - adapter    │ │ - binding    │ │ - binding    │
│ + onCreate()    │ │──────────────│ │ - translator │ │ - translator │
│ + checkFirst    │ │ + onCreate() │ │──────────────│ │ - tts        │
│   Launch()      │ │ + sendMsg()  │ │ + translate()│ │──────────────│
└─────────────────┘ └──────────────┘ └──────────────┘ │ + startVoice│
                                                        │   Input()   │
                                                        └──────────────┘

┌──────────────────────────────────────────────────────────────┐
│                      AIChatViewModel                          │
│───────────────────────────────────────────────────────────────│
│ - _reply: MutableStateFlow<String>                           │
│ - conversationHistory: MutableList<Message>                  │
│───────────────────────────────────────────────────────────────│
│ + askAI(userText: String)                                    │
│ + getChatStateJson(messages: List<ChatMessage>): String     │
│ + restoreChatState(jsonString: String): List<ChatMessage>   │
└──────────────────────────────────────────────────────────────┘
                         │
                         │ uses
                         ↓
┌──────────────────────────────────────────────────────────────┐
│                       GroqClient                              │
│───────────────────────────────────────────────────────────────│
│ - api: GroqApiService                                        │
│───────────────────────────────────────────────────────────────│
│ + chat(request: GroqRequest): GroqResponse                  │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│                      EmailService                             │
│───────────────────────────────────────────────────────────────│
│ - SENDER_EMAIL: String                                       │
│ - SENDER_PASSWORD: String                                    │
│───────────────────────────────────────────────────────────────│
│ + sendOtpEmail(recipientEmail: String, otp: String): Boolean │
└──────────────────────────────────────────────────────────────┘
```

**Key Relationships:**
- **Inheritance**: Activities extend BaseActivity for common functionality
- **Composition**: ViewModels contain business logic for Activities
- **Dependency**: Activities depend on Database, API services
- **Association**: Entities are managed by DAOs

---

### 4.1.3 OBJECT DIAGRAM

The Object Diagram shows instances of classes at a specific point in time.

```
┌─────────────────────────┐
│ app: TranslatorApp      │
│─────────────────────────│
│ database = db1          │
└───────────┬─────────────┘
            │
            ↓
┌─────────────────────────────────┐
│ db1: AppDatabase                │
│─────────────────────────────────│
│ historyDao = historyDao1        │
│ savedItemDao = savedDao1        │
└─────────────────────────────────┘
            │
            ↓
┌──────────────────────────────────────────────────────────┐
│ history1: HistoryEntity                                  │
│──────────────────────────────────────────────────────────│
│ id = 1                                                   │
│ type = "translation"                                     │
│ inputText = "Hello"                                      │
│ outputText = "Hola"                                      │
│ workspaceData = null                                     │
│ timestamp = 1707398400000                                │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│ history2: HistoryEntity                                  │
│──────────────────────────────────────────────────────────│
│ id = 2                                                   │
│ type = "ai_chat"                                         │
│ inputText = "What is machine learning?"                 │
│ outputText = "Machine learning is..."                   │
│ workspaceData = "{\"messages\":[...]}"                  │
│ timestamp = 1707398500000                                │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│ mainActivity: MainMenuActivity                           │
│──────────────────────────────────────────────────────────│
│ binding = activityMainMenuBinding                        │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│ aiChatActivity: AIChatActivity                           │
│──────────────────────────────────────────────────────────│
│ viewModel = aiChatViewModel1                             │
│ adapter = aiMessageAdapter1                              │
└──────────────────────────────────────────────────────────┘
            │
            ↓
┌──────────────────────────────────────────────────────────┐
│ aiChatViewModel1: AIChatViewModel                        │
│──────────────────────────────────────────────────────────│
│ _reply = MutableStateFlow("")                            │
│ conversationHistory = [systemMsg, userMsg1, aiMsg1]      │
└──────────────────────────────────────────────────────────┘
```

---

### 4.1.4 STATE DIAGRAM

The State Diagram shows the different states of the application and transitions between them.

```
                    ┌──────────────┐
                    │  App Launch  │
                    └──────┬───────┘
                           │
                           ↓
                    ┌──────────────┐
                    │ Check Auth   │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              │                         │
              ↓                         ↓
    ┌──────────────────┐      ┌──────────────────┐
    │ Not Authenticated│      │  Authenticated   │
    └────────┬─────────┘      └────────┬─────────┘
             │                          │
             ↓                          ↓
    ┌──────────────────┐      ┌──────────────────┐
    │ Language Selection│      │   Main Menu      │
    └────────┬─────────┘      └────────┬─────────┘
             │                          │
             └──────────┬───────────────┘
                        │
                        ↓
              ┌──────────────────┐
              │   Main Menu      │
              │   (Active State) │
              └────────┬─────────┘
                       │
       ┌───────────────┼───────────────┬──────────────┐
       │               │               │              │
       ↓               ↓               ↓              ↓
┌─────────────┐ ┌─────────────┐ ┌──────────┐ ┌──────────────┐
│Translation  │ │ AI Features │ │ History  │ │   Settings   │
│   Mode      │ │    Mode     │ │  Mode    │ │     Mode     │
└─────┬───────┘ └─────┬───────┘ └────┬─────┘ └──────┬───────┘
      │               │               │              │
      │               │               │              │
      ↓               ↓               ↓              ↓
┌─────────────┐ ┌─────────────┐ ┌──────────┐ ┌──────────────┐
│ Processing  │ │ AI Processing│ │ Viewing  │ │  Configuring │
└─────┬───────┘ └─────┬───────┘ └────┬─────┘ └──────┬───────┘
      │               │               │              │
      │               │               │              │
      ↓               ↓               ↓              ↓
┌─────────────┐ ┌─────────────┐ ┌──────────┐ ┌──────────────┐
│  Display    │ │  Display    │ │  Display │ │   Applied    │
│  Result     │ │  Result     │ │  Items   │ │   Settings   │
└─────┬───────┘ └─────┬───────┘ └────┬─────┘ └──────┬───────┘
      │               │               │              │
      └───────────────┴───────────────┴──────────────┘
                      │
                      ↓
              ┌──────────────────┐
              │ Save to History/ │
              │  Cloud Sync      │
              └──────────────────┘
                      │
                      ↓
              ┌──────────────────┐
              │  Return to Menu  │
              └──────────────────┘
```

**States:**
1. **App Launch**: Initial state
2. **Authentication Check**: Verify user status
3. **Language Selection**: First-time setup
4. **Main Menu**: Primary navigation hub
5. **Feature States**: Translation, AI, History, Settings
6. **Processing States**: Active computation
7. **Result Display**: Show outputs
8. **Data Persistence**: Save to database/cloud

---

### 4.1.5 ACTIVITY DIAGRAM

The Activity Diagram shows the workflow for the AI Summarizer feature.

```
        ┌─────────────────┐
        │  User Opens     │
        │  AI Summarizer  │
        └────────┬────────┘
                 │
                 ↓
        ┌─────────────────┐
        │  Select PDF     │
        │  Document       │
        └────────┬────────┘
                 │
                 ↓
        ┌─────────────────┐
        │  Validate File  │
        │  (Size < 50MB)  │
        └────────┬────────┘
                 │
        ┌────────┴────────┐
        │                 │
        ↓                 ↓
   ┌─────────┐      ┌─────────┐
   │  Valid  │      │ Invalid │
   └────┬────┘      └────┬────┘
        │                │
        │                ↓
        │         ┌─────────────┐
        │         │ Show Error  │
        │         │   Message   │
        │         └─────────────┘
        │
        ↓
┌──────────────────┐
│  Extract Text    │
│  Using PDFBox    │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  Show Feature    │
│  Selection Menu  │
│  - Summary       │
│  - Flashcards    │
│  - Quiz          │
│  - Questions     │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  User Selects    │
│  Feature         │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  Prepare Groq    │
│  API Request     │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  Send Request    │
│  to Groq API     │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  Show Loading    │
│  Indicator       │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  Receive AI      │
│  Response        │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  Parse & Format  │
│  Response        │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  Display Result  │
│  in Dialog/      │
│  New Activity    │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  Save to         │
│  History         │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  User Can:       │
│  - Copy Text     │
│  - Share         │
│  - Save          │
│  - Close         │
└──────────────────┘
```

---

### 4.1.6 SEQUENCE DIAGRAM

The Sequence Diagram shows the interaction flow for Chat Translation.

```
User          ChatTranslate    MLKitTranslator    TranslationDao    HistoryDao
 │            Activity                                  │              │
 │                │                                     │              │
 │─Enter Text────>│                                     │              │
 │                │                                     │              │
 │                │──Select Languages──>                │              │
 │                │                                     │              │
 │                │──translate()──────>                 │              │
 │                │                   │                 │              │
 │                │                   │──Download Model─┤              │
 │                │                   │  (if needed)    │              │
 │                │                   │                 │              │
 │                │                   │──Translate Text─┤              │
 │                │                   │                 │              │
 │                │<──Translation─────│                 │              │
 │                │   Result          │                 │              │
 │                │                                     │              │
 │<─Display───────│                                     │              │
 │  Translation   │                                     │              │
 │                │                                     │              │
 │                │──Save Translation────────────────>  │              │
 │                │                                     │              │
 │                │──Save to History──────────────────────────────>   │
 │                │                                     │              │
 │                │<─Success Confirmation───────────────┼──────────────│
 │                │                                     │              │
 │<─Show Saved────│                                     │              │
 │  Confirmation  │                                     │              │
 │                │                                     │              │
```

**Sequence Flow:**
1. User enters text in ChatTranslateActivity
2. User selects source and target languages
3. Activity calls MLKitTranslator.translate()
4. Translator downloads model if not available
5. Translation is performed on-device
6. Result is returned to Activity
7. Activity displays translation to user
8. Translation is saved to database
9. Entry is added to history
10. User receives confirmation

---

### 4.1.7 COMPONENT DIAGRAM

The Component Diagram shows the major components and their dependencies.

```
┌────────────────────────────────────────────────────────────────┐
│                      Presentation Layer                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  Activities  │  │  Fragments   │  │   Adapters   │         │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘         │
│         │                  │                  │                 │
│         └──────────────────┴──────────────────┘                 │
└────────────────────────┬───────────────────────────────────────┘
                         │
                         ↓
┌────────────────────────────────────────────────────────────────┐
│                      ViewModel Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ AIChatVM     │  │ SummarizerVM │  │  ScannerVM   │         │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘         │
│         │                  │                  │                 │
│         └──────────────────┴──────────────────┘                 │
└────────────────────────┬───────────────────────────────────────┘
                         │
                         ↓
┌────────────────────────────────────────────────────────────────┐
│                      Repository Layer                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   AuthRepo   │  │ TranslateRepo│  │   AIRepo     │         │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘         │
└─────────┼──────────────────┼──────────────────┼────────────────┘
          │                  │                  │
          ↓                  ↓                  ↓
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  Data Sources   │  │  ML Kit         │  │  API Services   │
│  ┌───────────┐  │  │  ┌───────────┐  │  │  ┌───────────┐  │
│  │   Room    │  │  │  │Translation│  │  │  │ Groq API  │  │
│  │  Database │  │  │  │    API    │  │  │  │  Service  │  │
│  └───────────┘  │  │  └───────────┘  │  │  └───────────┘  │
│  ┌───────────┐  │  │  ┌───────────┐  │  │  ┌───────────┐  │
│  │ Firebase  │  │  │  │    OCR    │  │  │  │ Firebase  │  │
│  │ Firestore │  │  │  │    API    │  │  │  │   Auth    │  │
│  └───────────┘  │  │  └───────────┘  │  │  └───────────┘  │
│  ┌───────────┐  │  │                 │  │                 │
│  │DataStore  │  │  │                 │  │                 │
│  └───────────┘  │  │                 │  │                 │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

**Component Layers:**
1. **Presentation**: UI components (Activities, Fragments, Adapters)
2. **ViewModel**: Business logic and state management
3. **Repository**: Data access abstraction
4. **Data Sources**: Local database, ML Kit, APIs

---

### 4.1.8 COLLABORATION DIAGRAM

The Collaboration Diagram shows object interactions for AI Content Scanner.

```
                    1: Input Text/Image
        ┌───────────────────────────────────────┐
        │                                       │
        ↓                                       │
┌──────────────────┐                           │
│  User Interface  │                           │
│ (Scanner Activity)│                           │
└────────┬─────────┘                           │
         │                                      │
         │ 2: Process Input                    │
         ↓                                      │
┌──────────────────┐                           │
│  ScannerViewModel│                           │
└────────┬─────────┘                           │
         │                                      │
         │ 3: Extract Text (if image)          │
         ↓                                      │
┌──────────────────┐                           │
│  ML Kit OCR      │                           │
└────────┬─────────┘                           │
         │                                      │
         │ 4: Text Extracted                   │
         ↓                                      │
┌──────────────────┐                           │
│  ScannerViewModel│                           │
└────────┬─────────┘                           │
         │                                      │
         │ 5: Detect AI Content                │
         ↓                                      │
┌──────────────────┐                           │
│   Groq API       │                           │
│  (Detection)     │                           │
└────────┬─────────┘                           │
         │                                      │
         │ 6: Detection Result (%)             │
         ↓                                      │
┌──────────────────┐                           │
│  ScannerViewModel│                           │
└────────┬─────────┘                           │
         │                                      │
         │ 7: Display Result                   │
         ↓                                      │
┌──────────────────┐                           │
│  User Interface  │                           │
└────────┬─────────┘                           │
         │                                      │
         │ 8: Request Humanization             │
         ↓                                      │
┌──────────────────┐                           │
│  ScannerViewModel│                           │
└────────┬─────────┘                           │
         │                                      │
         │ 9: Humanize Content                 │
         ↓                                      │
┌──────────────────┐                           │
│   Groq API       │                           │
│  (Humanization)  │                           │
└────────┬─────────┘                           │
         │                                      │
         │ 10: Humanized Text                  │
         ↓                                      │
┌──────────────────┐                           │
│  ScannerViewModel│                           │
└────────┬─────────┘                           │
         │                                      │
         │ 11: Display Humanized Text          │
         └───────────────────────────────────────┘
```

---

### 4.1.9 DATA FLOW DIAGRAM

**Level 0: Context Diagram**

```
                    ┌──────────────────────┐
                    │                      │
        User ──────>│  Language Translator │<────── Groq AI API
                    │  App with AI         │
        User <──────│  Features            │──────> Firebase
                    │                      │
                    └──────────────────────┘
                             │
                             ↓
                        ML Kit APIs
```

**Level 1: Main Processes**

```
┌─────────┐
│  User   │
└────┬────┘
     │
     │ Input Text/Voice/Image
     ↓
┌────────────────────────────────────────────────────────────┐
│                    1.0 Translation Process                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ 1.1 Chat     │  │ 1.2 Voice    │  │ 1.3 Live OCR │    │
│  │ Translation  │  │ Translation  │  │ Translation  │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
└────────────────────────┬───────────────────────────────────┘
                         │
                         ↓
                    ┌─────────┐
                    │ ML Kit  │
                    └────┬────┘
                         │
                         ↓ Translated Text
                    ┌─────────┐
                    │  User   │
                    └─────────┘

┌─────────┐
│  User   │
└────┬────┘
     │
     │ AI Request
     ↓
┌────────────────────────────────────────────────────────────┐
│                    2.0 AI Features Process                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ 2.1 AI Chat  │  │ 2.2 AI       │  │ 2.3 AI       │    │
│  │              │  │ Summarizer   │  │ Content      │    │
│  │              │  │              │  │ Scanner      │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│  ┌──────────────┐                                         │
│  │ 2.4 AI       │                                         │
│  │ Podcast      │                                         │
│  └──────────────┘                                         │
└────────────────────────┬───────────────────────────────────┘
                         │
                         ↓
                    ┌─────────┐
                    │Groq API │
                    └────┬────┘
                         │
                         ↓ AI Response
                    ┌─────────┐
                    │  User   │
                    └─────────┘

┌─────────┐
│  User   │
└────┬────┘
     │
     │ Data Request
     ↓
┌────────────────────────────────────────────────────────────┐
│                    3.0 Data Management                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ 3.1 History  │  │ 3.2 Saved    │  │ 3.3 Cloud    │    │
│  │ Management   │  │ Items        │  │ Sync         │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
└────────────────────────┬───────────────────────────────────┘
                         │
                         ↓
                ┌────────┴────────┐
                │                 │
                ↓                 ↓
           ┌─────────┐      ┌─────────┐
           │  Room   │      │Firebase │
           │Database │      │Firestore│
           └────┬────┘      └────┬────┘
                │                │
                └────────┬───────┘
                         │
                         ↓ Retrieved Data
                    ┌─────────┐
                    │  User   │
                    └─────────┘
```

**Level 2: AI Summarizer Process**

```
┌─────────┐
│  User   │
└────┬────┘
     │
     │ Upload PDF
     ↓
┌──────────────────┐
│ 2.2.1 Validate   │
│ File Size        │
└────┬─────────────┘
     │
     │ Valid File
     ↓
┌──────────────────┐
│ 2.2.2 Extract    │
│ Text (PDFBox)    │
└────┬─────────────┘
     │
     │ Extracted Text
     ↓
┌──────────────────┐
│ 2.2.3 Select     │
│ Feature Type     │
└────┬─────────────┘
     │
     │ Feature Request
     ↓
┌──────────────────┐
│ 2.2.4 Send to    │
│ Groq API         │
└────┬─────────────┘
     │
     │ API Response
     ↓
┌──────────────────┐
│ 2.2.5 Parse &    │
│ Format Result    │
└────┬─────────────┘
     │
     │ Formatted Result
     ↓
┌──────────────────┐
│ 2.2.6 Display    │
│ to User          │
└────┬─────────────┘
     │
     │ Save Request
     ↓
┌──────────────────┐
│ 2.2.7 Save to    │
│ Database         │
└──────────────────┘
```

---

### 4.1.10 DEPLOYMENT DIAGRAM

The Deployment Diagram shows the physical deployment of the system.

```
┌─────────────────────────────────────────────────────────────┐
│                     Android Device                           │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │         Language Translator App (APK)              │    │
│  │                                                     │    │
│  │  ┌──────────────┐  ┌──────────────┐              │    │
│  │  │ Presentation │  │  ViewModel   │              │    │
│  │  │    Layer     │  │    Layer     │              │    │
│  │  └──────────────┘  └──────────────┘              │    │
│  │                                                     │    │
│  │  ┌──────────────────────────────────────────┐    │    │
│  │  │         Room Database (SQLite)           │    │    │
│  │  │  - history.db                            │    │    │
│  │  │  - translations.db                       │    │    │
│  │  │  - saved_items.db                        │    │    │
│  │  └──────────────────────────────────────────┘    │    │
│  │                                                     │    │
│  │  ┌──────────────────────────────────────────┐    │    │
│  │  │      ML Kit Models (Downloaded)          │    │    │
│  │  │  - translate_en_es.tflite                │    │    │
│  │  │  - translate_en_hi.tflite                │    │    │
│  │  │  - ocr_model.tflite                      │    │    │
│  │  └──────────────────────────────────────────┘    │    │
│  │                                                     │    │
│  │  ┌──────────────────────────────────────────┐    │    │
│  │  │         Shared Preferences               │    │    │
│  │  │  - user_preferences                      │    │    │
│  │  │  - theme_settings                        │    │    │
│  │  │  - language_settings                     │    │    │
│  │  └──────────────────────────────────────────┘    │    │
│  └─────────────────────────────────────────────────┘    │
│                                                              │
└──────────────────┬───────────────────────────────────────────┘
                   │
                   │ HTTPS
                   │
        ┌──────────┼──────────┬──────────────┐
        │                     │              │
        ↓                     ↓              ↓
┌───────────────┐   ┌───────────────┐   ┌──────────────┐
│  Groq Cloud   │   │ Firebase      │   │ Google ML    │
│  Platform     │   │ Services      │   │ Kit Services │
│               │   │               │   │              │
│ ┌───────────┐ │   │ ┌───────────┐ │   │ ┌──────────┐ │
│ │  AI API   │ │   │ │   Auth    │ │   │ │Translation│ │
│ │  Server   │ │   │ │  Service  │ │   │ │  Models  │ │
│ └───────────┘ │   │ └───────────┘ │   │ └──────────┘ │
│               │   │               │   │              │
│ ┌───────────┐ │   │ ┌───────────┐ │   │ ┌──────────┐ │
│ │ LLM Models│ │   │ │ Firestore │ │   │ │   OCR    │ │
│ │ (llama)   │ │   │ │  Database │ │   │ │  Models  │ │
│ └───────────┘ │   │ └───────────┘ │   │ └──────────┘ │
└───────────────┘   └───────────────┘   └──────────────┘
```

**Deployment Components:**

1. **Android Device**:
   - App APK with all code
   - Local Room database
   - Downloaded ML models
   - Cached data and preferences

2. **Groq Cloud Platform**:
   - AI API servers
   - Large Language Models (LLaMA)
   - Request processing infrastructure

3. **Firebase Services**:
   - Authentication service
   - Firestore NoSQL database
   - Cloud storage

4. **Google ML Kit Services**:
   - Translation model repository
   - OCR model repository
   - Model download service

---

## 4.2 SYSTEM ARCHITECTURE

### 4.2.1 Overall System Architecture

```
┌───────────────────────────────────────────────────────────────────┐
│                         PRESENTATION LAYER                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │  Activities │  │  Fragments  │  │   Adapters  │              │
│  │  - Main Menu│  │  - Dialogs  │  │  - RecyclerView│           │
│  │  - Chat     │  │  - Bottom   │  │  - ViewPager│              │
│  │  - Voice    │  │    Sheets   │  │  - List     │              │
│  │  - AI       │  │             │  │    Adapters │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              View Binding & Data Binding                  │   │
│  └──────────────────────────────────────────────────────────┘   │
└────────────────────────────┬───────────────────────────────────────┘
                             │
                             ↓
┌───────────────────────────────────────────────────────────────────┐
│                         VIEWMODEL LAYER                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │AIChatVM     │  │SummarizerVM │  │ ScannerVM   │              │
│  │             │  │             │  │             │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │         LiveData / StateFlow / Coroutines                 │   │
│  └──────────────────────────────────────────────────────────┘   │
└────────────────────────────┬───────────────────────────────────────┘
                             │
                             ↓
┌───────────────────────────────────────────────────────────────────┐
│                        REPOSITORY LAYER                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │Translation  │  │   AI        │  │   Auth      │              │
│  │ Repository  │  │ Repository  │  │ Repository  │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │         Data Source Abstraction & Caching                 │   │
│  └──────────────────────────────────────────────────────────┘   │
└────────────────────────────┬───────────────────────────────────────┘
                             │
                             ↓
┌───────────────────────────────────────────────────────────────────┐
│                        DATA LAYER                                  │
│                                                                    │
│  ┌─────────────────────┐  ┌─────────────────────┐               │
│  │   Local Storage     │  │   Remote Services   │               │
│  │                     │  │                     │               │
│  │  ┌───────────────┐  │  │  ┌───────────────┐ │               │
│  │  │ Room Database │  │  │  │   Groq API    │ │               │
│  │  │ - Entities    │  │  │  │   - Chat      │ │               │
│  │  │ - DAOs        │  │  │  │   - Summarize │ │               │
│  │  │ - Converters  │  │  │  │   - Scan      │ │               │
│  │  └───────────────┘  │  │  └───────────────┘ │               │
│  │                     │  │                     │               │
│  │  ┌───────────────┐  │  │  ┌───────────────┐ │               │
│  │  │  DataStore    │  │  │  │   Firebase    │ │               │
│  │  │  Preferences  │  │  │  │   - Auth      │ │               │
│  │  └───────────────┘  │  │  │   - Firestore │ │               │
│  │                     │  │  └───────────────┘ │               │
│  │  ┌───────────────┐  │  │                     │               │
│  │  │  File System  │  │  │  ┌───────────────┐ │               │
│  │  │  - Images     │  │  │  │   ML Kit      │ │               │
│  │  │  - PDFs       │  │  │  │   - Translation│ │               │
│  │  │  - Cache      │  │  │  │   - OCR       │ │               │
│  │  └───────────────┘  │  │  └───────────────┘ │               │
│  └─────────────────────┘  └─────────────────────┘               │
└───────────────────────────────────────────────────────────────────┘
```

### 4.2.2 Technology Stack

**Frontend (Android)**:
- Kotlin 1.8+
- Android SDK 24-36
- Material Design 3
- ViewBinding
- RecyclerView

**Architecture**:
- MVVM Pattern
- Repository Pattern
- Dependency Injection (Manual)
- Clean Architecture Principles

**Local Storage**:
- Room Database (SQLite)
- DataStore (Preferences)
- File System (Cache)

**Networking**:
- Retrofit 2.9
- OkHttp 4.11
- Gson Converter
- Coroutines

**Machine Learning**:
- Google ML Kit
  - Translation API
  - Text Recognition API
- On-device models

**Cloud Services**:
- Firebase Auth
- Firebase Firestore
- Groq AI API

**Background Processing**:
- Kotlin Coroutines
- WorkManager
- Services

---

