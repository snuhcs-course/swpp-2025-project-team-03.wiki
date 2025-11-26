# Summary of Test Files

## Frontend

### Unit Tests

#### ViewModel Tests

- AssignmentViewModelTest - Tests assignment ViewModel state management and data flow
- AssignmentViewModelFlowTest - Tests Flow collection and state updates in assignment ViewModel
- AuthViewModelTest - Tests authentication ViewModel logic
- ClassViewModelTest - Tests class management ViewModel
- DashboardViewModelTest - Tests dashboard ViewModel
- LoginUiModelsTest - Tests login UI state models
- MainLayoutViewModelTest - Tests main layout ViewModel
- ReportViewModelTest - Tests report ViewModel
- SignupUiModelsTest - Tests signup UI state models
- StudentViewModelTest - Tests student ViewModel
- TeacherAssignmentViewModelTest - Tests teacher assignment ViewModel
- TeacherClassViewModelTest - Tests teacher class ViewModel

#### Repository Tests

- AssignmentRepositoryTest - Tests assignment repository methods
- AuthRepositoryTest - Tests authentication repository
- AuthExceptionsTest - Tests authentication exception handling
- ClassRepositoryTest - Tests class repository
- DashboardRepositoryTest - Tests dashboard repository
- ReportRepositoryTest - Tests report repository
- StudentRepositoryTest - Tests student repository

#### Data Model Tests

- AssignmentDataModelsTest - Tests assignment data models
- AssignmentModelsTest - Tests assignment models
- ClassModelsTest - Tests class models
- EnumModelsTest - Tests enum models
- OnboardingDataTest - Tests onboarding data models
- QuestionResultModelsTest - Tests question result models
- ReportModelsTest - Tests report models
- StudentModelsTest - Tests student models
- UserModelsTest - Tests user models

#### Network Tests

- ApiConfigTest - Tests API configuration
- ApiServiceDefaultImplsTest - Tests API service default implementations
- ApiServiceModelsTest - Tests API service models
- BuilderPatternTest - Tests builder pattern implementations
- NetworkModelsTest - Tests network models
- TokenManagerTest - Tests JWT token management

#### UI Component Tests

- ButtonTest - Tests button component
- CardTest - Tests card component
- StatsCardTest - Tests stats card component

#### Navigation Tests

- GetPageTitleTest - Tests page title generation logic
- NavigationHelperTest - Tests navigation helper functions
- RecentAssignmentTest - Tests recent assignment logic
- VoiceTutorScreensTest - Tests navigation screen definitions

#### Utility Tests

- AudioConfigTest - Tests audio configuration
- AudioRecorderDataClassesTest - Tests audio recorder data classes
- AudioRecorderHelperTest - Tests audio recorder helper functions
- AudioRecorderTest - Tests audio recorder functionality
- DateUtilsTest - Tests date utility functions
- ErrorMessageMapperTest - Tests error message mapping
- FileManagerTest - Tests file management utilities
- OfflineManagerTest - Tests offline data management
- PermissionUtilsTest - Tests permission utility functions
- RecordingStateTest - Tests recording state management
- StatisticsUtilsTest - Tests statistics calculation utilities
- TutorialPreferencesTest - Tests tutorial preferences storage
- WavFileConverterTest - Tests WAV file conversion

#### Theme Tests

- ColorTest - Tests color theme definitions
- ThemeManagerTest - Tests theme management
- TypeTest - Tests typography definitions

#### Application Tests

- ExampleUnitTest - Basic unit test example
- MainActivityUnitTest - Tests MainActivity unit logic
- ScreenDataClassesTest - Tests screen data classes
- VoiceTutorApplicationUnitTest - Tests application initialization

#### Dependency Injection Tests

- NetworkModuleTest - Tests network module configuration

### Android Test (Instrumentation)

#### Application & Activity Tests

- ExampleInstrumentedTest - Basic instrumentation test example
- MainActivityTest - Tests MainActivity UI and lifecycle
- VoiceTutorApplicationTest - Tests application initialization with Hilt

#### Audio Tests

- AudioRecorderInstrumentedTest - Tests audio recording on device

#### Component Tests

- ButtonTest - Tests button component rendering and interactions
- CardTest - Tests card component rendering and click handling
- HeaderTest - Tests header component with title and icons
- OnboardingPagerTest - Tests onboarding tutorial pager
- ProgressBarTest - Tests progress bar component
- StatsCardTest - Tests stats card component
- TextFieldTest - Tests text field component

#### Navigation Tests

- MainLayoutCoverageTest - Tests main layout coverage including page titles
- MainLayoutStudentNavigationTest - Tests student navigation flows
- MainLayoutTeacherNavigationTest - Tests teacher navigation flows
- NavigationFlowTest - Tests complete navigation flows
- VoiceTutorNavigationCallbackTest - Tests navigation callbacks
- VoiceTutorNavigationCoverageTest - Tests navigation route coverage
- VoiceTutorNavigationLaunchedEffectTest - Tests LaunchedEffect in navigation
- VoiceTutorNavigationRouteCoverageTest - Tests all navigation routes
- VoiceTutorNavigationTest - Tests navigation functionality

#### Screen Tests

- AllAssignmentsScreenCoverageTest - Tests assignment list screen coverage
- AllStudentsScreenTest - Tests all students screen
- AppInfoScreenTest - Tests app info screen
- AssignmentDetailScreenTest - Tests assignment detail screen
- AssignmentDetailedResultsScreenHighCoverageTest - Tests detailed results screen with high coverage
- AssignmentDetailedResultsScreenTest - Tests assignment detailed results screen
- AssignmentScreenCoverageTest - Tests assignment screen coverage
- AssignmentScreenTest - Tests assignment screen
- AuthIntegrationTest - Tests authentication integration flow
- CreateAssignmentScreenCoverageTest - Tests assignment creation screen coverage
- CreateAssignmentScreenHighCoverageTest - Tests assignment creation with high coverage
- CreateAssignmentScreenTest - Tests assignment creation screen
- EditAssignmentScreenHighCoverageTest - Tests assignment editing with high coverage
- EditAssignmentScreenTest - Tests assignment edit screen
- HighCoverageScreensIntegrationTest - Tests high coverage screen integration
- LoginScreenTest - Tests login screen
- NoRecentAssignmentScreenTest - Tests no recent assignment screen
- ReportAndSettingsScreenTest - Tests report and settings screen
- ScreenCoverageExpansionTest - Tests screen coverage expansion
- ScreensRenderingTest - Tests screen rendering
- SettingsScreenCoverageTest - Tests settings screen coverage
- SignupScreenCoverageTest - Tests signup screen coverage
- SignupScreenTest - Tests signup screen
- SimpleLoginScreenTest - Tests simple login screen
- StudentDashboardScreenTest - Tests student dashboard screen
- StudentScreenEdgeCasesTest - Tests student screen edge cases
- TeacherAssignmentDetailScreenTest - Tests teacher assignment detail screen
- TeacherAssignmentResultsScreenTest - Tests teacher assignment results screen
- TeacherClassesScreenTest - Tests teacher classes screen
- TeacherDashboardScreenTest - Tests teacher dashboard screen
- TeacherStudentAssignmentDetailScreenCoverageTest - Tests teacher student assignment detail coverage
- TeacherStudentAssignmentDetailScreenTest - Tests teacher student assignment detail screen
- TeacherStudentsScreenCoverageTest - Tests teacher students screen coverage
- TeacherStudentsScreenTest - Tests teacher students screen

#### Theme Tests

- ThemeManagerCoverageTest - Tests theme manager coverage

#### ViewModel Integration Tests

- AssignmentViewModelIntegrationTest - Tests assignment ViewModel integration
- StudentViewModelIntegrationTest - Tests student ViewModel integration
- SupportingViewModelIntegrationTest - Tests supporting ViewModel integration

## Backend

### Unit Tests

#### Model Tests

- accounts/tests/test_models.py - Tests User model creation, validation, and relationships
- assignments/tests/test_assignment_unit.py - Tests assignment model unit operations
- assignments/tests/test_assignment_unit_branch.py - Tests assignment model branch coverage
- catalog/tests/test_models.py - Tests Subject model
- courses/tests/test_models.py - Tests CourseClass and Enrollment models
- questions/tests/test_models.py - Tests Question model
- submissions/tests/test_models.py - Tests PersonalAssignment, Answer, and Submission models

#### Serializer Tests

- accounts/tests/test_serializers.py - Tests signup, login request serializers
- courses/tests/test_courseclass_serializers.py - Tests class serializers
- courses/tests/test_request_serializers.py - Tests course request serializers
- questions/tests/test_request_serializers.py - Tests question request serializers
- questions/tests/test_tail_question_serializer.py - Tests tail question serializer
- reports/tests/test_serializers.py - Tests report serializers

#### Utility Function Tests

- assignments/tests/test_assignment_unit.py - Tests assignment utility functions
- courses/tests/test_courseclass_unit.py - Tests course class utility functions
- courses/tests/test_student_unit.py - Tests student utility functions
- questions/tests/test_base_question_generator.py - Tests base question generation
- questions/tests/test_pdf_to_text.py - Tests PDF to text conversion
- reports/tests/test_parse_curriculum_unit.py - Tests curriculum unit parsing
- reports/tests/test_reports_unit.py - Tests report generation utilities
- submissions/tests/test_extract_features_from_script.py - Tests semantic feature extraction from script
- submissions/tests/test_feature_extractor.py - Tests acoustic and semantic feature extraction

#### API Endpoint Tests (Unit)

- accounts/tests/test_signup_login.py - Tests signup and login endpoints
- assignments/tests/test_assignment_apis.py - Tests assignment API endpoints
- assignments/tests/test_assignment_detail_view.py - Tests assignment detail endpoint
- assignments/tests/test_assignment_list_view.py - Tests assignment list endpoint
- assignments/tests/test_assignment_results_view.py - Tests assignment results endpoint
- assignments/tests/test_s3_upload_check_view.py - Tests S3 upload check endpoint
- assignments/tests/test_teacher_dashboard_stats_view.py - Tests teacher dashboard stats endpoint
- catalog/tests/test_views.py - Tests catalog subjects endpoint
- core/tests/test_health_view.py - Tests health check endpoint
- courses/tests/test_courseclass_apis.py - Tests class API endpoints
- courses/tests/test_exception_handling.py - Tests exception handling in course endpoints
- courses/tests/test_student_apis.py - Tests student API endpoints
- courses/tests/test_student_classes_view.py - Tests student classes endpoint
- questions/tests/test_questions_apis.py - Tests question generation endpoint
- reports/tests/test_analyze_achievement_edge_cases.py - Tests achievement analysis edge cases
- reports/tests/test_reports_apis.py - Tests report generation endpoint
- submissions/tests/test_answer_correctness_view.py - Tests answer correctness endpoint
- submissions/tests/test_answer_submit_view.py - Tests answer submission endpoint
- submissions/tests/test_personal_assignment_apis.py - Tests personal assignment API endpoints
- submissions/tests/test_personal_assignment_complete_view.py - Tests personal assignment completion endpoint
- submissions/tests/test_personal_assignment_recent_view.py - Tests recent personal assignment endpoint

### Integration Tests

- tests/test_integration.py - Tests complete teacher workflow (signup → class creation → student enrollment → assignment creation)
- tests/test_integration.py - Tests complete student workflow (signup → assignment access → submission)
- tests/test_integration.py - Tests error handling across modules
- tests/test_integration.py - Tests cross-module integration (assignment creation triggers personal assignments)
- tests/test_integration.py - Tests class deletion cascades to related data
- tests/test_integration.py - Tests API response format consistency
