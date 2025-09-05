# Push and Pull Payment Request System Implementation Approach

## Overview
Implementing a comprehensive payment request system enabling users to request money (pull) and send payment requests (push) with real-time notifications and bulk processing capabilities.

## Technical Architecture

### 1. System Design

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Mobile App    │────▶│   API Gateway    │────▶│ Payment Service │
└─────────────────┘     └──────────────────┘     └─────────────────┘
         │                        │                         │
         │                        ▼                         ▼
         │              ┌──────────────────┐     ┌─────────────────┐
         └─────────────▶│ WebSocket Server │     │   Database      │
                        └──────────────────┘     └─────────────────┘
                                  │
                                  ▼
                        ┌──────────────────┐
                        │ Push Notification │
                        └──────────────────┘
```

### 2. Data Models

```kotlin
// Payment Request Models
data class PaymentRequest(
    val id: String,
    val type: PaymentRequestType,
    val requesterId: String,
    val requesterName: String,
    val recipientId: String,
    val recipientName: String,
    val amount: Money,
    val description: String?,
    val category: PaymentCategory?,
    val status: PaymentRequestStatus,
    val createdAt: Long,
    val expiresAt: Long,
    val metadata: Map<String, Any>? = null,
    val attachments: List<Attachment>? = null
)

enum class PaymentRequestType {
    PUSH, // User requests someone to pay them
    PULL  // User requests to pay someone
}

enum class PaymentRequestStatus {
    PENDING,
    ACCEPTED,
    REJECTED,
    CANCELLED,
    EXPIRED,
    PROCESSING,
    COMPLETED,
    FAILED
}

data class BulkPaymentRequest(
    val id: String,
    val requesterId: String,
    val requests: List<BulkRequestItem>,
    val totalAmount: Money,
    val description: String?,
    val splitType: SplitType,
    val createdAt: Long
)

data class BulkRequestItem(
    val recipientId: String,
    val recipientName: String,
    val amount: Money?,
    val percentage: Double?,
    val customMessage: String?
)

enum class SplitType {
    EQUAL,      // Split equally among all
    CUSTOM,     // Custom amounts per person
    PERCENTAGE  // Percentage-based split
}

data class PaymentRequestAction(
    val requestId: String,
    val action: RequestAction,
    val actorId: String,
    val timestamp: Long,
    val comment: String? = null
)

enum class RequestAction {
    ACCEPT, REJECT, CANCEL, REMIND
}
```

### 3. API Endpoints

```kotlin
interface PaymentRequestService {
    // Create requests
    @POST("payment-requests/push")
    suspend fun createPushRequest(@Body request: CreatePushRequestDto): PaymentRequest
    
    @POST("payment-requests/pull")
    suspend fun createPullRequest(@Body request: CreatePullRequestDto): PaymentRequest
    
    @POST("payment-requests/bulk")
    suspend fun createBulkRequest(@Body request: CreateBulkRequestDto): BulkPaymentRequest
    
    // Manage requests
    @GET("payment-requests")
    suspend fun getRequests(
        @Query("type") type: String? = null,
        @Query("status") status: String? = null,
        @Query("page") page: Int = 1,
        @Query("limit") limit: Int = 20
    ): PaginatedResponse<PaymentRequest>
    
    @GET("payment-requests/{id}")
    suspend fun getRequestDetails(@Path("id") requestId: String): PaymentRequest
    
    @POST("payment-requests/{id}/accept")
    suspend fun acceptRequest(
        @Path("id") requestId: String,
        @Body payload: AcceptRequestDto
    ): PaymentResponse
    
    @POST("payment-requests/{id}/reject")
    suspend fun rejectRequest(
        @Path("id") requestId: String,
        @Body reason: RejectRequestDto
    ): Response
    
    @POST("payment-requests/{id}/cancel")
    suspend fun cancelRequest(@Path("id") requestId: String): Response
    
    @POST("payment-requests/{id}/remind")
    suspend fun sendReminder(@Path("id") requestId: String): Response
}
```

### 4. Real-time Updates Implementation

```kotlin
// WebSocket connection for real-time updates
class PaymentRequestWebSocketManager(
    private val webSocketUrl: String,
    private val authToken: String
) {
    private val _requestUpdates = MutableSharedFlow<PaymentRequestUpdate>()
    val requestUpdates: SharedFlow<PaymentRequestUpdate> = _requestUpdates
    
    private var webSocket: WebSocket? = null
    
    fun connect() {
        val client = OkHttpClient.Builder()
            .pingInterval(30, TimeUnit.SECONDS)
            .build()
            
        val request = Request.Builder()
            .url(webSocketUrl)
            .header("Authorization", "Bearer $authToken")
            .build()
            
        webSocket = client.newWebSocket(request, object : WebSocketListener() {
            override fun onMessage(webSocket: WebSocket, text: String) {
                val update = Json.decodeFromString<PaymentRequestUpdate>(text)
                _requestUpdates.tryEmit(update)
            }
            
            override fun onFailure(
                webSocket: WebSocket,
                t: Throwable,
                response: Response?
            ) {
                // Handle reconnection
                reconnectWithBackoff()
            }
        })
    }
}

data class PaymentRequestUpdate(
    val type: UpdateType,
    val requestId: String,
    val status: PaymentRequestStatus?,
    val data: Map<String, Any>?
)

enum class UpdateType {
    NEW_REQUEST,
    STATUS_CHANGED,
    REQUEST_EXPIRED,
    PAYMENT_COMPLETED
}
```

### 5. UI Implementation

#### Payment Request Creation
```kotlin
@Composable
fun CreatePaymentRequestScreen(
    viewModel: PaymentRequestViewModel = koinViewModel(),
    onRequestCreated: () -> Unit,
    onBackClick: () -> Unit
) {
    var requestType by remember { mutableStateOf(PaymentRequestType.PUSH) }
    var selectedContacts by remember { mutableStateOf(listOf<Contact>()) }
    var amount by remember { mutableStateOf("") }
    var description by remember { mutableStateOf("") }
    var splitType by remember { mutableStateOf(SplitType.EQUAL) }
    
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp)
    ) {
        // Request type selector
        SegmentedButton(
            options = listOf("Request Money", "Send Money Request"),
            selectedOption = if (requestType == PaymentRequestType.PUSH) 0 else 1,
            onOptionSelected = { 
                requestType = if (it == 0) PaymentRequestType.PUSH else PaymentRequestType.PULL
            }
        )
        
        // Contact selection
        ContactSelector(
            selectedContacts = selectedContacts,
            onContactsSelected = { selectedContacts = it },
            allowMultiple = true
        )
        
        // Amount input with split options
        if (selectedContacts.size > 1) {
            SplitAmountSection(
                totalAmount = amount,
                contacts = selectedContacts,
                splitType = splitType,
                onSplitTypeChange = { splitType = it },
                onAmountsChanged = { /* Update individual amounts */ }
            )
        } else {
            AmountInputField(
                amount = amount,
                onAmountChange = { amount = it },
                label = "Amount"
            )
        }
        
        // Description
        OutlinedTextField(
            value = description,
            onValueChange = { description = it },
            label = { Text("Description (optional)") },
            modifier = Modifier.fillMaxWidth()
        )
        
        // Action buttons
        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceBetween
        ) {
            TextButton(onClick = onBackClick) {
                Text("Cancel")
            }
            
            Button(
                onClick = {
                    viewModel.createRequest(
                        type = requestType,
                        recipients = selectedContacts,
                        amount = amount.toDoubleOrNull() ?: 0.0,
                        description = description,
                        splitType = if (selectedContacts.size > 1) splitType else null
                    )
                },
                enabled = selectedContacts.isNotEmpty() && amount.isNotEmpty()
            ) {
                Text("Send Request")
            }
        }
    }
}
```

#### Request Management Dashboard
```kotlin
@Composable
fun PaymentRequestDashboard(
    viewModel: PaymentRequestDashboardViewModel = koinViewModel()
) {
    val requests by viewModel.requests.collectAsStateWithLifecycle()
    val pendingCount by viewModel.pendingCount.collectAsStateWithLifecycle()
    
    Column {
        // Summary cards
        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceEvenly
        ) {
            SummaryCard(
                title = "Pending",
                count = pendingCount,
                icon = Icons.Default.Schedule
            )
            
            SummaryCard(
                title = "Sent",
                count = viewModel.sentCount,
                icon = Icons.Default.Send
            )
            
            SummaryCard(
                title = "Received",
                count = viewModel.receivedCount,
                icon = Icons.Default.Inbox
            )
        }
        
        // Tab layout
        var selectedTab by remember { mutableStateOf(0) }
        TabRow(selectedTabIndex = selectedTab) {
            Tab(
                selected = selectedTab == 0,
                onClick = { selectedTab = 0 },
                text = { Text("All") }
            )
            Tab(
                selected = selectedTab == 1,
                onClick = { selectedTab = 1 },
                text = { Text("Sent") }
            )
            Tab(
                selected = selectedTab == 2,
                onClick = { selectedTab = 2 },
                text = { Text("Received") }
            )
        }
        
        // Request list
        LazyColumn {
            items(
                items = requests,
                key = { it.id }
            ) { request ->
                SwipeableRequestCard(
                    request = request,
                    onAccept = { viewModel.acceptRequest(request.id) },
                    onReject = { viewModel.rejectRequest(request.id) },
                    onRemind = { viewModel.sendReminder(request.id) },
                    onClick = { /* Navigate to details */ }
                )
            }
        }
    }
}
```

### 6. Notification System

```kotlin
class PaymentRequestNotificationManager(
    private val context: Context,
    private val notificationRepository: NotificationRepository
) {
    fun showNewRequestNotification(request: PaymentRequest) {
        val notification = createNotification {
            setContentTitle("New Payment Request")
            setContentText("${request.requesterName} requested ${request.amount.format()}")
            setSmallIcon(R.drawable.ic_payment_request)
            setPriority(NotificationCompat.PRIORITY_HIGH)
            setCategory(NotificationCompat.CATEGORY_MESSAGE)
            
            // Quick actions
            addAction(
                R.drawable.ic_accept,
                "Accept",
                createAcceptPendingIntent(request.id)
            )
            addAction(
                R.drawable.ic_reject,
                "Reject",
                createRejectPendingIntent(request.id)
            )
        }
        
        notificationManager.notify(request.id.hashCode(), notification)
    }
    
    fun scheduleExpirationReminder(request: PaymentRequest) {
        val reminderTime = request.expiresAt - TimeUnit.HOURS.toMillis(24)
        
        WorkManager.getInstance(context)
            .enqueueUniqueWork(
                "reminder_${request.id}",
                ExistingWorkPolicy.REPLACE,
                OneTimeWorkRequestBuilder<ReminderWorker>()
                    .setInputData(workDataOf("requestId" to request.id))
                    .setInitialDelay(
                        reminderTime - System.currentTimeMillis(),
                        TimeUnit.MILLISECONDS
                    )
                    .build()
            )
    }
}
```

### 7. Bulk Processing Implementation

```kotlin
class BulkPaymentProcessor(
    private val paymentService: PaymentRequestService,
    private val transactionManager: TransactionManager
) {
    suspend fun processBulkRequest(
        bulkRequest: BulkPaymentRequest,
        selectedItems: List<String>
    ): BulkProcessResult {
        return coroutineScope {
            val results = selectedItems.map { itemId ->
                async {
                    try {
                        val item = bulkRequest.requests.find { it.recipientId == itemId }
                            ?: return@async ProcessResult.Skipped(itemId)
                            
                        paymentService.acceptRequest(
                            requestId = "${bulkRequest.id}_$itemId",
                            payload = AcceptRequestDto(
                                amount = item.amount ?: calculateAmount(bulkRequest, item),
                                accountId = getDefaultAccountId()
                            )
                        )
                        
                        ProcessResult.Success(itemId)
                    } catch (e: Exception) {
                        ProcessResult.Failed(itemId, e.message)
                    }
                }
            }.awaitAll()
            
            BulkProcessResult(
                totalRequests = selectedItems.size,
                successful = results.filterIsInstance<ProcessResult.Success>().size,
                failed = results.filterIsInstance<ProcessResult.Failed>().size,
                details = results
            )
        }
    }
}
```

### 8. Testing Strategy

```kotlin
class PaymentRequestViewModelTest {
    @Test
    fun `create push request with valid data succeeds`() = runTest {
        val viewModel = PaymentRequestViewModel(mockService)
        
        viewModel.createRequest(
            type = PaymentRequestType.PUSH,
            recipients = listOf(testContact),
            amount = 100.0,
            description = "Test request"
        )
        
        assertEquals(PaymentRequestState.Success, viewModel.state.value)
        verify(mockService).createPushRequest(any())
    }
    
    @Test
    fun `bulk request splits amount equally when split type is EQUAL`() {
        val calculator = BulkAmountCalculator()
        val amounts = calculator.calculate(
            totalAmount = 100.0,
            recipientCount = 4,
            splitType = SplitType.EQUAL
        )
        
        assertEquals(listOf(25.0, 25.0, 25.0, 25.0), amounts)
    }
}
```

### 9. Performance Optimizations

1. **Request Caching**: Cache frequently accessed requests
2. **Pagination**: Implement efficient pagination for request lists
3. **Batch Operations**: Process bulk actions in batches
4. **WebSocket Reconnection**: Implement exponential backoff for reconnections

### 10. Security Considerations

1. **Request Validation**: Validate all request parameters
2. **Rate Limiting**: Implement request creation limits
3. **Authorization**: Verify user permissions for each action
4. **Encryption**: Encrypt sensitive data in transit and at rest

This implementation provides a robust payment request system with real-time updates, bulk processing, and comprehensive user experience.