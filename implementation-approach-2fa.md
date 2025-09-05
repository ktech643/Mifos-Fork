# Two-Factor Authentication Implementation Approach

## Overview
Implementing a comprehensive 2FA system for the Mifos Mobile application with TOTP, biometric, and SMS OTP support.

## Technical Architecture

### 1. TOTP Implementation

#### Core Components
```kotlin
// New files to create in feature/auth module

// TOTP Service
interface TotpService {
    suspend fun generateSecret(): String
    suspend fun generateQrCode(secret: String, accountName: String): String
    suspend fun verifyCode(secret: String, code: String): Boolean
    suspend fun generateBackupCodes(): List<String>
}

// Biometric Service (expect/actual pattern)
expect class BiometricAuthService {
    suspend fun isAvailable(): Boolean
    suspend fun authenticate(): BiometricResult
    suspend fun saveCredentials(token: String)
    suspend fun getCredentials(): String?
}
```

#### API Endpoints Required
```kotlin
// Extend AuthenticationService
interface AuthenticationService {
    // Existing
    @POST(ApiEndPoints.AUTHENTICATION)
    suspend fun authenticate(@Body loginPayload: LoginPayload): User
    
    // New endpoints needed
    @POST("${ApiEndPoints.AUTHENTICATION}/2fa/setup")
    suspend fun setup2FA(@Body request: Setup2FARequest): Setup2FAResponse
    
    @POST("${ApiEndPoints.AUTHENTICATION}/2fa/verify")
    suspend fun verify2FA(@Body request: Verify2FARequest): AuthResponse
    
    @POST("${ApiEndPoints.AUTHENTICATION}/2fa/disable")
    suspend fun disable2FA(@Body request: Disable2FARequest): Response
    
    @POST("${ApiEndPoints.AUTHENTICATION}/sms/send")
    suspend fun sendSmsOtp(@Body request: SmsOtpRequest): SmsOtpResponse
    
    @POST("${ApiEndPoints.AUTHENTICATION}/sms/verify")
    suspend fun verifySmsOtp(@Body request: VerifySmsRequest): AuthResponse
}
```

### 2. UI/UX Flow

#### Setup Flow
1. **Settings Screen Enhancement**
   - Add "Security" section with 2FA toggle
   - Show current 2FA status
   - Options for TOTP, SMS, Biometric

2. **TOTP Setup Screen**
   ```kotlin
   @Composable
   fun TotpSetupScreen(
       onBackClick: () -> Unit,
       onSetupComplete: () -> Unit
   ) {
       // QR Code display
       // Manual entry option
       // Backup codes display
       // Verification step
   }
   ```

3. **Biometric Setup**
   ```kotlin
   @Composable
   fun BiometricSetupScreen(
       onBackClick: () -> Unit,
       onSetupComplete: () -> Unit
   ) {
       // Platform-specific biometric enrollment
       // Fallback options
       // Success confirmation
   }
   ```

#### Login Flow Enhancement
```kotlin
// Modified login flow
sealed interface LoginStep {
    object Credentials : LoginStep
    data class TwoFactorRequired(val methods: List<TwoFactorMethod>) : LoginStep
    object Success : LoginStep
}

@Composable
fun EnhancedLoginScreen(
    viewModel: LoginViewModel = koinViewModel()
) {
    val loginStep by viewModel.loginStep.collectAsStateWithLifecycle()
    
    when (loginStep) {
        is LoginStep.Credentials -> CredentialsForm()
        is LoginStep.TwoFactorRequired -> TwoFactorForm(loginStep.methods)
        is LoginStep.Success -> LaunchEffect(Unit) { navigateToHome() }
    }
}
```

### 3. Security Implementation

#### Secure Storage
```kotlin
// Platform-specific secure storage
expect class SecureStorage {
    fun saveSecretKey(key: String)
    fun getSecretKey(): String?
    fun saveBiometricToken(token: String)
    fun getBiometricToken(): String?
    fun clear()
}

// Android implementation using EncryptedSharedPreferences
actual class SecureStorage {
    private val masterKey = MasterKey.Builder(context)
        .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
        .build()
        
    private val prefs = EncryptedSharedPreferences.create(
        context,
        "mifos_secure_prefs",
        masterKey,
        EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
        EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
    )
}
```

#### Session Management
```kotlin
class Enhanced2FASessionManager {
    private var sessionToken: String? = null
    private var twoFactorToken: String? = null
    private var sessionExpiry: Long = 0
    
    fun createSession(authResponse: AuthResponse) {
        sessionToken = authResponse.sessionToken
        twoFactorToken = authResponse.twoFactorToken
        sessionExpiry = System.currentTimeMillis() + authResponse.expiresIn
    }
    
    fun requiresReauthentication(): Boolean {
        return System.currentTimeMillis() > sessionExpiry
    }
    
    fun requires2FA(): Boolean {
        return twoFactorToken == null && sessionToken != null
    }
}
```

### 4. Implementation Steps

#### Phase 1: Core Infrastructure (Week 1)
1. Create security module structure
2. Implement SecureStorage for all platforms
3. Set up TOTP library integration
4. Create base 2FA models and services

#### Phase 2: TOTP Implementation (Week 2)
1. Implement TOTP generation and verification
2. Create QR code generation
3. Build setup UI screens
4. Add backup codes functionality

#### Phase 3: Biometric Integration (Week 3)
1. Android biometric implementation
2. iOS Face ID/Touch ID support
3. Fallback mechanisms
4. Testing on various devices

#### Phase 4: SMS OTP (Week 4)
1. SMS service integration
2. Rate limiting implementation
3. Retry logic
4. Phone number verification

#### Phase 5: Integration & Testing (Week 5-6)
1. Login flow integration
2. Settings integration
3. Error handling
4. Comprehensive testing

### 5. Testing Strategy

#### Unit Tests
```kotlin
class TotpServiceTest {
    @Test
    fun `verify valid TOTP code returns true`() {
        val secret = "JBSWY3DPEHPK3PXP"
        val validCode = generateCurrentCode(secret)
        
        assertTrue(totpService.verifyCode(secret, validCode))
    }
    
    @Test
    fun `verify invalid TOTP code returns false`() {
        val secret = "JBSWY3DPEHPK3PXP"
        
        assertFalse(totpService.verifyCode(secret, "000000"))
    }
}
```

#### Integration Tests
- Test complete 2FA setup flow
- Verify login with different 2FA methods
- Test fallback mechanisms
- Validate session management

### 6. Migration Strategy

1. **Gradual Rollout**
   - Feature flag for 2FA
   - Optional for existing users
   - Mandatory for new users after testing

2. **User Communication**
   - In-app notifications about 2FA
   - Setup guides and tutorials
   - Support documentation

### 7. Error Handling

```kotlin
sealed class TwoFactorError : Error() {
    object InvalidCode : TwoFactorError()
    object TooManyAttempts : TwoFactorError()
    object BiometricNotAvailable : TwoFactorError()
    object BiometricFailed : TwoFactorError()
    object SmsDeliveryFailed : TwoFactorError()
    object NetworkError : TwoFactorError()
}

fun handleTwoFactorError(error: TwoFactorError): String {
    return when (error) {
        is TwoFactorError.InvalidCode -> "Invalid verification code"
        is TwoFactorError.TooManyAttempts -> "Too many attempts. Please try again later"
        // ... other cases
    }
}
```

### 8. Performance Considerations

1. **Code Generation**: Cache TOTP codes for 30-second windows
2. **Biometric**: Store encrypted tokens to avoid repeated authentication
3. **SMS**: Implement retry with exponential backoff
4. **QR Code**: Generate on-demand, not pre-cached

This implementation approach ensures a secure, user-friendly 2FA system that maintains backward compatibility while providing multiple authentication options.