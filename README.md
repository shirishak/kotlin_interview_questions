# kotlin_interview_questions


1. Clean Architecture – Interview Questions
Very important
1. What is Clean Architecture in Android?
2. Why do we use Clean Architecture?
3. What are the three main layers in Clean Architecture?
4. Explain Presentation, Domain and Data layers.
5. What is the Dependency Rule?
6. Which layer should depend on which layer?
7. Why should the Domain layer be independent?
8. What is separation of concerns?
9. What is the difference between MVVM and Clean Architecture?
10. Can we use MVVM without Clean Architecture?
11. Can we use Clean Architecture without MVVM?
12. Why do we create separate packages for each layer?
13. What is the difference between a package and a Gradle module?
14. What are the advantages of multi-module architecture?
15. How do you implement Clean Architecture in a real Android project?
Scenario-based questions
16. Your application has 50 screens. How would you organize the architecture?
17. Your API response changes frequently. How can you avoid changing UI code?
18. Your ViewModel contains 500 lines of code. How would you refactor it?
19. Your business logic is written inside Composable functions. What problems can occur?
20. Your team wants to replace Retrofit with Ktor. How would Clean Architecture help?
21. You need to add another data source, such as Room. Which layer should change?
22. Two screens need the same business logic. How would you reuse it?
23. How would you explain Clean Architecture to a new Android developer?
2. Retrofit – Interview Questions
Very important
1. What is Retrofit?
2. Why do we use Retrofit in Android?
3. What is the difference between Retrofit and OkHttp?
4. What is a REST API?
5. What is the difference between GET, POST, PUT, PATCH and DELETE?
6. What is the purpose of @GET?
7. What is @POST?
8. What is @Body?
9. What is @Path?
10. What is @Query?
11. What is @Header?
12. What is Response<T>?
13. What is the difference between Response<T> and a direct return type?
14. Why do we use suspend with Retrofit?
15. What is a base URL?
16. Why must a Retrofit base URL end with /?
17. What is a Converter Factory?
18. What is Gson?
19. What is Moshi?
20. What is an Interceptor?
21. What is HttpLoggingInterceptor?
22. How do you add authorization tokens to API requests?
23. How do you handle HTTP error codes?
24. How do you handle API timeout?
25. How do you implement API pagination?
Scenario-based questions
26. API returns HTTP 200 but an empty list. How do you handle it?
27. API returns HTTP 401. What should happen?
28. API returns HTTP 500. How do you handle it?
29. API works in Postman but fails in Android. How do you debug it?
30. API takes 30 seconds to respond. How do you handle it?
31. API response contains a nullable field. How do you handle it?
32. API returns 1000 records. How do you display them efficiently?
33. API returns an incorrect date format. How do you parse it?
34. Your token expires during an API request. How do you refresh it?
35. How do you cancel an API request when the user leaves the screen?
3. Kotlin Coroutines – Interview Questions
1. What are Coroutines?
2. Why do we use Coroutines in Android?
3. What is a suspend function?
4. What is the difference between a normal function and a suspend function?
5. What is CoroutineScope?
6. What is viewModelScope?
7. What is lifecycleScope?
8. What is Dispatchers.IO?
9. What is Dispatchers.Main?
10. What is Dispatchers.Default?
11. What is the difference between launch and async?
12. What is Deferred?
13. What is withContext()?
14. What is structured concurrency?
15. What is coroutine cancellation?
16. What is a SupervisorJob?
17. What is the difference between coroutineScope and supervisorScope?
18. How does Retrofit support Coroutines?
19. Why should we avoid GlobalScope?
20. What is exception handling in Coroutines?
Scenario-based questions
21. API request runs on the main thread. What happens?
22. User clicks a button multiple times. How do you prevent duplicate requests?
23. Screen closes while API is running. What happens?
24. Two API calls need to execute simultaneously. How do you implement this?
25. First API call depends on the second API call's response. How do you handle it?
26. One coroutine fails while another succeeds. How do you handle it?
27. How do you implement retry logic?
28. How do you prevent a coroutine cancellation exception from being swallowed?
4. Flow, StateFlow and SharedFlow
1. What is Kotlin Flow?
2. What is the difference between Flow and StateFlow?
3. What is the difference between StateFlow and SharedFlow?
4. What is MutableStateFlow?
5. What is asStateFlow()?
6. Why do we use StateFlow in ViewModel?
7. What is collect()?
8. What is collectLatest()?
9. What is stateIn()?
10. What is shareIn()?
11. What is a cold Flow?
12. What is a hot Flow?
13. What is the difference between LiveData and StateFlow?
14. What is distinctUntilChanged()?
15. What is combine()?
Scenario-based questions
16. API data changes, but the UI does not update. What will you check?
17. Your Flow emits the same value repeatedly. How can you avoid unnecessary updates?
18. You need to observe two API responses together. Which Flow operator would you use?
19. You want to show a one-time navigation event. Would you use StateFlow or SharedFlow?
20. Multiple collectors observe the same Flow. What should you consider?
5. UI State – Very Important
1. What is UI State?
2. Why should we maintain UI State in ViewModel?
3. What is a sealed class?
4. What is a data class?
5. Why did we use a data class for PostUiState?
6. What is the difference between val and var?
7. Why do we use isLoading?
8. Why is error nullable?
9. Why do we use emptyList()?
10. What is unidirectional data flow?
11. What is the difference between UI State and UI Events?
12. What is state hoisting in Compose?
13. What is recomposition?
14. What is collectAsState()?
15. What is collectAsStateWithLifecycle()?
Scenario-based questions
16. How do you display a loading indicator while API is running?
17. How do you show an error message?
18. API returns an empty list. Should you show an error or empty screen?
19. Old data should remain visible while refreshing. How would you design UI State?
20. API fails, but previously loaded data exists. How do you preserve it?
21. User clicks Retry. How do you update the UI?
22. Two API calls run on the same screen. How would you represent their states independently?
6. Hilt – Dependency Injection
Very important
1. What is Dependency Injection?
2. What is Hilt?
3. Why do we use Hilt in Android?
4. What is the difference between Dagger and Hilt?
5. What is @HiltAndroidApp?
6. What is @AndroidEntryPoint?
7. What is @HiltViewModel?
8. What is @Inject?
9. What is @Module?
10. What is @InstallIn?
11. What is @Provides?
12. What is @Binds?
13. What is @Singleton?
14. What is SingletonComponent?
15. What is ViewModelComponent?
16. What is the difference between @Provides and @Binds?
17. Why do we use constructor injection?
18. What is dependency graph?
19. How does Hilt provide Retrofit to Repository?
20. How does Hilt provide UseCase to ViewModel?
Scenario-based questions
21. Hilt says MissingBinding for PostRepository. How do you fix it?
22. hiltViewModel() shows Unresolved reference. What do you check?
23. Application crashes because Hilt cannot create ViewModel. How do you debug?
24. You have two Retrofit instances. How do you manage them?
25. You want different Retrofit instances for production and staging. What do you use?
26. You need to inject an interface. How do you configure Hilt?
27. You have multiple implementations of the same interface. How do you distinguish them?
28. What happens if you forget @HiltAndroidApp?
29. What happens if you forget @AndroidEntryPoint?
30. Why should you avoid creating Retrofit manually inside ViewModel?
7. Repository Pattern
1. What is Repository Pattern?
2. Why do we use Repository?
3. What is Repository Interface?
4. What is Repository Implementation?
5. Why should the interface be in Domain?
6. Why should implementation be in Data?
7. Can Repository access both Room and Retrofit?
8. What is the difference between Repository and UseCase?
9. Why should ViewModel not directly call Retrofit?
10. Can one Repository have multiple API services?
Scenario-based questions
11. API and Room both contain user data. Which source should Repository return?
12. API is unavailable. Can Repository return cached data?
13. You need to switch from Retrofit to Ktor. What changes?
14. Two screens need the same API data. How do you avoid duplicate implementation?
15. Repository returns null unexpectedly. How do you debug?
16. How do you implement offline-first architecture?
17. How would you handle data synchronization between local and remote sources?
8. UseCase – Business Logic
1. What is UseCase?
2. Why do we need UseCase?
3. What is the difference between UseCase and Repository?
4. Why should UseCase belong to Domain?
5. What is operator fun invoke()?
6. Can UseCase have multiple dependencies?
7. Can one ViewModel use multiple UseCases?
8. Can multiple ViewModels use the same UseCase?
9. Should every Repository function have a separate UseCase?
10. Where should validation logic be written?
Scenario-based questions
11. You need to fetch posts and filter them. Where do you implement filtering?
12. You need to fetch user details and then user orders. How do you organize the UseCases?
13. Three screens use the same business rule. How do you reuse it?
14. Your UseCase contains API-specific Retrofit code. Is this correct?
15. Your ViewModel contains complex business calculations. How would you refactor it?
9. DTO, Domain Model and Mapper
1. What is DTO?
2. What is a Domain Model?
3. What is an Entity in Android architecture?
4. What is the difference between DTO and Domain Model?
5. Why should we not directly use DTO in Compose UI?
6. What is a Mapper?
7. Why do we use extension functions for mapping?
8. What is serialization?
9. What is deserialization?
10. How do you handle nullable API fields?
11. What is @SerializedName?
12. How do you handle different API and Kotlin property names?
Scenario-based questions
13. API returns user_name, but your Kotlin property is userName. How do you map it?
14. API adds a new field. Will your UI break?
15. API sometimes returns null for title. How do you handle it?
16. API returns an object, but your UI expects a list. Where should conversion happen?
17. API returns different date formats. Where do you convert dates?
18. You have different DTOs for two endpoints representing the same domain object. How do you handle them?
10. Jetpack Compose Integration
1. What is Jetpack Compose?
2. What is a Composable function?
3. What is recomposition?
4. What is remember?
5. What is rememberSaveable?
6. What is State Hoisting?
7. What is collectAsState()?
8. What is collectAsStateWithLifecycle()?
9. What is LazyColumn?
10. What is the difference between Column and LazyColumn?
11. What is key in LazyColumn?
12. What is Scaffold?
13. What is Modifier?
14. What is hiltViewModel()?
15. What is the difference between hiltViewModel() and viewModel()?
16. What is the role of ViewModel in Compose?
17. How do you handle navigation in Compose?
18. How do you implement pull-to-refresh?
19. How do you implement pagination?
20. How do you optimize unnecessary recompositions?
Scenario-based questions
21. Compose screen recomposes frequently. How do you debug?
22. LazyColumn displays duplicate items. What can be wrong?
23. API returns 1000 posts and scrolling is slow. How do you optimize?
24. You rotate the screen and lose data. How do you handle it?
25. User navigates back to the screen. Should API be called again?
26. How do you preserve scroll position?
27. How do you display loading, empty and error screens in Compose?
11. Error Handling and Result
1. What is Kotlin Result?
2. What is Result.success()?
3. What is Result.failure()?
4. What is fold()?
5. What is try-catch?
6. What is the difference between an HTTP error and a network exception?
7. What is IOException?
8. What is SocketTimeoutException?
9. What is CancellationException?
10. Why should CancellationException be rethrown?
11. How do you create a custom error class?
12. How do you manage error messages centrally?
Scenario-based questions
13. Internet is disconnected. What will your app display?
14. Server returns HTTP 404. What happens?
15. Server returns HTTP 403. What is the difference from 401?
16. JSON parsing fails. How do you handle it?
17. User presses Retry five times. How do you avoid unnecessary requests?
18. API returns success, but body is null. How do you handle it?
12. Unit Testing and Mocking
1. What is Unit Testing?
2. Why do we need Unit Testing?
3. What is JUnit?
4. What is MockK?
5. What is Mockito?
6. What is a Fake Repository?
7. What is a Mock Object?
8. What is the difference between Mock and Fake?
9. How do you test a suspend function?
10. What is runTest()?
11. How do you test StateFlow?
12. How do you test UseCase?
13. How do you test ViewModel?
14. How do you test Repository?
15. What is code coverage?
Scenario-based questions
16. API is unavailable during testing. How do you test your application?
17. ViewModel returns incorrect state. How do you debug using unit tests?
18. UseCase depends on Repository. How do you mock Repository?
19. How do you test loading, success and error states?
20. How do you test an empty API response?
21. How do you verify that Repository was called exactly once?
13. Real-time Android project scenario questions
Senior-level interview focus
These are the questions where interviewers want to understand how you think, debug and design a real application.
API integration scenarios
1. You are developing an e-commerce app. Product API takes 5 seconds to respond. How do you manage loading and user experience?
2. Product API succeeds, but image URLs are broken. How do you handle it?
3. API returns 20 products. User scrolls to the bottom. How do you load the next 20?
4. API returns duplicate records. How do you prevent duplicate items?
5. User clicks Refresh while the previous API request is running. What should happen?
6. Two API calls need to run in parallel. How do you implement them?
7. API response changes from a list to an object. How do you adapt your architecture?
8. Your app needs an access token in every API request. How do you implement this?
9. API returns HTTP 200 but contains a business-level error. How do you handle it?
10. How would you implement automatic token refresh?
Architecture scenarios
11. Your ViewModel directly accesses Retrofit. Your technical lead asks you to follow Clean Architecture. What changes will you make?
12. Your Repository has 30 API methods. How would you organize it?
13. You have multiple feature modules. How do you share common dependencies?
14. You want to reuse a UseCase in different features. How would you organize it?
15. Your application has both offline and online functionality. How would you design the Data layer?
16. Your team wants to replace Gson with Moshi. Which files should change?
17. You have a large application with 100 screens. Would you choose feature-based or layer-based package organization?
18. A developer puts all business logic in the Repository. Is that correct?
19. You need to introduce caching without changing your UI. How would you do it?
20. How do you make your architecture easy to maintain and test?
UI State scenarios
21. User sees loading, but the API has already returned data. How do you debug?
22. User sees a blank screen when the API returns an empty list. How would you improve the UI?
23. You want to display old posts while fetching new posts. How would you modify PostUiState?
24. User clicks Retry, but the loading indicator does not appear. What could be wrong?
25. Two independent API requests are running. One succeeds and the other fails. How would you represent both states?
26. User leaves the screen during an API request. Should the request continue?
27. You want to show a Snackbar for a one-time error. Would you use UI State or UI Event?
28. How do you preserve the UI state during configuration changes?
Hilt and debugging scenarios
29. Your application crashes with a Hilt MissingBinding error. How do you find the missing dependency?
30. You have two implementations of UserRepository. How do you inject the correct one?
31. Your ViewModel constructor has five dependencies. Is that a problem?
32. You accidentally create Retrofit in multiple places. What problems can occur?
33. Your Hilt ViewModel works in one Activity but not another. What will you check?
34. Hilt generates compilation errors after changing Gradle versions. How would you troubleshoot?
35. How would you create separate development, staging and production API configurations?
14. Practical coding round questions
These are common tasks interviewers can ask you to implement in Android Studio.
No.	Coding task	Important concepts
1	Integrate JSONPlaceholder API	Retrofit
2	Create PostDto	Kotlin data class
3	Convert DTO to Domain model	Mapper
4	Create Repository interface	Abstraction
5	Implement Repository	API integration
6	Create GetPostsUseCase	Business logic
7	Inject Retrofit using Hilt	DI
8	Inject UseCase into ViewModel	Hilt
9	Create loading/success/error UI	StateFlow
10	Display posts in LazyColumn	Compose
11	Add Retry button	Error handling
12	Add pull-to-refresh	Compose + API
13	Add search and filtering	Flow + UseCase
14	Add Room caching	Local database
15	Add pagination	Paging
16	Write ViewModel tests	JUnit
17	Write UseCase tests	MockK
18	Handle token refresh	OkHttp Authenticator
19	Add network error handling	Exception handling
20	Add offline-first support	Repository + Room
15. Advanced questions for 5–6 years experience
These questions help distinguish a developer who understands architecture from someone who only knows annotations.
1. What is the difference between Clean Architecture and Hexagonal Architecture?
2. What is Dependency Inversion Principle?
3. Explain SOLID principles with Android examples.
4. What is the difference between dependency injection and service locator?
5. What is the difference between compile-time and runtime dependency injection?
6. What are qualifiers in Hilt?
7. What is assisted injection?
8. What is the difference between @Singleton and @ActivityRetainedScoped?
9. What is the difference between StateFlow and SharedFlow in a multi-screen application?
10. How do you prevent memory leaks in Android?
11. How do you handle concurrent API requests?
12. How do you design a scalable multi-module Android application?
13. What is an offline-first application?
14. What is the Outbox Pattern?
15. What is the difference between optimistic and pessimistic updates?
16. How do you manage API versioning?
17. How do you implement centralized logging?
18. How do you monitor API performance in production?
19. How do you handle backward compatibility when API contracts change?
20. How do you improve application startup performance?
21. How do you manage dependencies in a large Android codebase?
22. How do you prevent unnecessary object creation?
23. What are the advantages and disadvantages of using UseCases?
24. How do you handle a Repository that requires data from three different APIs?
25. How would you migrate an existing legacy Android application to Clean Architecture?
16. Top 20 questions you must prepare first
If an interviewer gives you only 30–45 minutes, these are the questions I would prioritize.
Preparation tracker
0/20 completed
[ ] 1. Explain your project's Clean Architecture.
[ ] 2. Explain the complete API integration flow.
[ ] 3. What is the difference between MVVM and Clean Architecture?
[ ] 4. Why do we use Repository Interface?
[ ] 5. Why do we use UseCase?
[ ] 6. What is Dependency Injection?
[ ] 7. Explain @Provides vs @Binds.
[ ] 8. Explain @HiltViewModel and @AndroidEntryPoint.
[ ] 9. What is Retrofit and how does it work?
[ ] 10. Why do we use suspend functions?
[ ] 11. Explain StateFlow vs SharedFlow.
[ ] 12. Explain UI State with loading, success and error.
[ ] 13. What happens when API returns HTTP 401?
[ ] 14. How do you handle network errors?
[ ] 15. How do you implement retry functionality?
[ ] 16. How do you implement Room caching with Retrofit?
[ ] 17. How do you write ViewModel unit tests?
[ ] 18. How do you prevent duplicate API calls?
[ ] 19. How do you implement pagination?
[ ] 20. Explain one real-time issue you faced and how you solved it.
17. How to explain your project in an interview
Practice this answer:
Project explanation – Sample answer

"I developed an Android application using Kotlin, Jetpack Compose and MVVM with Clean Architecture.

For network communication, I integrated Retrofit with a REST API. I created separate Data, Domain and Presentation layers.

In the Data layer, I implemented API services, DTO models, mappers and repository implementations.

In the Domain layer, I created repository interfaces, domain models and UseCases to separate business logic.

In the Presentation layer, I used ViewModel and StateFlow to manage UI states such as Loading, Success, Empty and Error.

I integrated Hilt for dependency injection to manage dependencies such as Retrofit, API services, repositories and UseCases.

I also focused on error handling, maintainability, separation of concerns and unit testing."
 Copy interview answer
18. Recommended learning resources
- Android official architecture guide
- Hilt official documentation
- Retrofit documentation
- Kotlin Coroutines
- Jetpack Compose documentation
- JSONPlaceholder dummy API
19. Let's start mock interviews
I recommend practising one question at a time instead of reading all 120+ questions.
Your Android mock interview
Interview level
Junior Android Developer
Mid-level – 3 to 4 years
Senior – 5 to 6 years
Interview topic
Complete Clean Architecture + Retrofit
Hilt + Dependency Injection
Kotlin Coroutines + Flow + StateFlow
Jetpack Compose + MVVM
Real-time scenario questions
Complete Android interview
Interview format
One question at a time
10 questions per round
Coding + scenario-based round
Explanation language
English
Telugu + English
Start my mock interview 
My suggestion: Start with Clean Architecture + Retrofit, then Hilt, then UI State and Flow. These are the foundation of the project and will help you answer many scenario-based questions confidently.
As this conversation gets longer, ChatGPT may lose track of details from earlier in the chat. Upgrade for more context in every conversation.
Upgrade to Plus
This might also interest you.
Ad
Ad options
Learn more
