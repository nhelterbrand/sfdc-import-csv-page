# REVISED LWC Migration Plan - Salesforce Best Practices 2026

## 🔍 Research Summary & Key Findings

Based on comprehensive research of Salesforce official documentation and 2026 best practices, this revised plan incorporates the following critical updates:

### Key Architectural Changes from Original Plan:

1. **✅ USER_MODE Security (New Spring '26 Best Practice)**
   - Use `WITH USER_MODE` instead of `Security.stripInaccessible()` where possible
   - Measurable performance benefits (reduced Apex CPU usage)
   - Overrides class-level `with sharing` for clearer intent

2. **✅ fflib Enterprise Patterns (Industry Standard)**
   - Implement proper Selector/Domain/Service layer separation
   - Use fflib-apex-common library for consistency
   - Better separation of concerns and testability

3. **✅ Lightning Datatable Performance Constraints**
   - Optimal: Max 1,000 rows × 5 columns
   - Initial load: Max 50 rows
   - Must use infinite scrolling (`enable-infinite-loading`)
   - Server-side pagination required

4. **✅ Bulk API 2.0 for Large Datasets**
   - For 50,000+ records, use Bulk API 2.0
   - Batch size: 200-500 records per operation
   - Queueable preferred over Batch for <50,000 records

5. **✅ PICKLES Framework for LWC Design**
   - Prototyping, Interaction, Composition focus
   - Separate dumb/presentational from smart/container components
   - Move server communication to upper layers

6. **✅ High Volume Platform Events (HVPE)**
   - Use `EventBus.publishAsync()` outside transaction context
   - Implement correlation IDs for traceability
   - Offload event processing to Queueable

---

## 📐 Revised Architecture

### Component Architecture (Aligned with PICKLES Framework)

```
csvImportApp (Lightning App Builder Page)
│
├── csvImportContainer (Smart/Container Component)
│   │   - Handles data fetching (Apex calls)
│   │   - Manages application state
│   │   - Orchestrates workflow
│   │   - Subscribes to Platform Events
│   │
│   ├── objectFieldSetSelector (Presentational)
│   │   │   - Dumb component, no Apex
│   │   │   - Receives options via @api
│   │   │   - Emits events upward
│   │   │
│   │   └── combobox (Base Lightning Component)
│   │
│   ├── csvUploadZone (Presentational)
│   │   │   - Drag/drop file upload
│   │   │   - Client-side CSV parsing only
│   │   │   - No server communication
│   │   │
│   │   └── Uses: Papa Parse (Static Resource)
│   │
│   ├── dataReviewGrid (Presentational)
│   │   │   - lightning-datatable wrapper
│   │   │   - Max 50 rows initially
│   │   │   - Infinite scrolling enabled
│   │   │   - Inline editing
│   │   │
│   │   └── columnMapper (Sub-component)
│   │       - Map CSV headers to SF fields
│   │       - Auto-match + manual override
│   │
│   ├── importConfigPanel (Presentational)
│   │   - Insert/Update/Upsert selection
│   │   - Batch size configuration
│   │   - Duplicate detection options
│   │
│   ├── progressIndicator (Smart - Platform Event Subscriber)
│   │   - Subscribes to Import_Progress__e
│   │   - Real-time progress updates
│   │   - lightning-progress-bar
│   │
│   └── errorViewer (Presentational)
│       - Displays failed records
│       - Download errors as CSV
│       - Retry failed records
```

**Design Principle**: Presentational components receive data via `@api` properties and communicate upward via CustomEvents. Only container components call Apex methods.

---

### Apex Architecture (fflib Enterprise Patterns)

```
Service Layer (Orchestration)
├── DataImportService.cls
│   - processImport(ImportRequest) → ImportResult
│   - Orchestrates Domain and Selector layers
│   - Handles chunking logic
│   - Publishes Platform Events
│   - No direct DML (delegates to Domain)
│
└── FieldSetService.cls
    - getObjectMetadata(objectName) → ObjectMetadata
    - getFieldSetMetadata(objectName, fieldSetName) → List<FieldMetadata>
    - Uses Selectors for queries
    - Caches metadata via Platform Cache

Domain Layer (Object-Specific Business Logic)
├── AccountsDomain.cls extends fflib_SObjectDomain
├── ContactsDomain.cls extends fflib_SObjectDomain
└── GenericDomain.cls (For dynamic object handling)
    - onBeforeInsert() - Validation logic
    - onAfterInsert() - Audit logging
    - validateRecords() - Field-level validation
    - Uses WITH USER_MODE for DML

Selector Layer (Query Logic)
├── AccountsSelector.cls extends fflib_SObjectSelector
├── ContactsSelector.cls extends fflib_SObjectSelector
└── GenericSelector.cls (For dynamic object queries)
    - selectById(Set<Id> ids) → List<SObject>
    - selectByExternalId(String field, Set<String> values)
    - WITH USER_MODE enforcement
    - Query optimization (LIMIT, indexed fields)

Utility Layer
├── CSVParserUtil.cls (Server-side fallback)
├── LookupMatchingUtil.cls (External ID resolution)
├── DuplicateDetectionUtil.cls (Find duplicates)
└── ErrorHandlingUtil.cls (Centralized error formatting)

Async Processing
├── DataImportQueueable.cls implements Queueable, Database.AllowsCallouts
│   - execute(QueueableContext) - Processes chunks
│   - Publishes Platform Events for progress
│   - Chains for next chunk if needed
│   - Handles <50,000 records
│
└── DataImportBatch.cls implements Database.Batchable (For 50,000+ records)
    - execute(scope) - Bulk API 2.0 integration
    - finish() - Final status update
```

---

## 🔒 Security Implementation (2026 Best Practices)

### Option 1: USER_MODE (Recommended - Spring '26)

```apex
public with sharing class AccountsSelector extends fflib_SObjectSelector {

    public List<Account> selectById(Set<Id> ids) {
        // USER_MODE respects CRUD, FLS, and sharing
        return (List<Account>) Database.query(
            newQueryFactory()
                .setCondition('Id IN :ids')
                .toSOQL()
            WITH USER_MODE  // ✅ New Spring '26 feature
        );
    }
}

public with sharing class AccountsDomain extends fflib_SObjectDomain {

    public override void onBeforeInsert() {
        // Validation logic
    }

    public void insertRecords() {
        // USER_MODE overrides class-level sharing declaration
        insert as user this.records;  // ✅ Explicit user context
    }
}
```

**Benefits**:
- ✅ Performance improvement (reduced CPU time vs stripInaccessible)
- ✅ Clearer intent (explicit at operation level)
- ✅ Overrides class-level `with sharing` for precise control

### Option 2: Security.stripInaccessible() (For Graceful Degradation)

```apex
public with sharing class DataImportService {

    public static void insertRecords(List<SObject> records) {
        // Check object-level CRUD
        String objectType = records[0].getSObjectType().getDescribe().getName();
        if (!Schema.getGlobalDescribe().get(objectType).getDescribe().isCreateable()) {
            throw new SecurityException('No create access to ' + objectType);
        }

        // Strip inaccessible fields (graceful degradation)
        SObjectAccessDecision decision = Security.stripInaccessible(
            AccessType.CREATABLE,
            records
        );

        // Get removed fields for user notification
        Map<String, Set<String>> removedFields = decision.getRemovedFields();
        if (!removedFields.isEmpty()) {
            // Notify user which fields were skipped
            logRemovedFields(removedFields);
        }

        insert decision.getRecords();
    }
}
```

**Use When**:
- Need to show users which fields were inaccessible
- Want to proceed with partial field sets
- Supporting older API versions

---

## 📊 Data Handling Strategy (Revised Based on Research)

### Client-Side vs Server-Side Processing Decision Matrix

| Records | Strategy | Technology | Reason |
|---------|----------|------------|--------|
| 1-50 | Client parse, Sync insert | Papa Parse → Apex sync | Immediate feedback, no async needed |
| 51-1,000 | Client parse, Chunked sync | Papa Parse → Apex chunks (200/batch) | Stay within limits, fast response |
| 1,001-10,000 | Client parse, Queueable | Papa Parse → Queueable (500/chunk) | Async required, Platform Events for progress |
| 10,001-50,000 | Client parse, Queueable chains | Papa Parse → Multiple Queueable jobs | Chain jobs, monitor via events |
| 50,000+ | Server upload, Bulk API 2.0 | ContentVersion → Batch Apex → Bulk API | File too large for client, use Bulk API |

### Lightning Datatable Display Strategy

**Research Finding**: Salesforce testing shows optimal performance with **max 1,000 rows × 5 columns**, and **50 rows initial load** for best display time.

**Implementation**:
```javascript
// dataReviewGrid.js
export default class DataReviewGrid extends LightningElement {
    @api fieldMetadata; // Columns
    allRecords = [];     // All parsed records (stored client-side)
    visibleRecords = []; // Currently displayed (max 50)

    INITIAL_LOAD = 50;
    LOAD_MORE_INCREMENT = 50;
    MAX_DISPLAY = 1000; // Hard limit per Salesforce guidance

    loadInitialData(parsedRecords) {
        this.allRecords = parsedRecords;
        this.visibleRecords = parsedRecords.slice(0, this.INITIAL_LOAD);
    }

    handleLoadMore() {
        const currentLength = this.visibleRecords.length;
        if (currentLength >= this.MAX_DISPLAY) {
            // Show warning: too many rows for optimal display
            this.showToast('Performance Warning',
                'Displaying more than 1,000 rows may cause performance issues. ' +
                'Consider filtering or processing in batches.',
                'warning'
            );
            return;
        }

        const nextBatch = this.allRecords.slice(
            currentLength,
            currentLength + this.LOAD_MORE_INCREMENT
        );
        this.visibleRecords = [...this.visibleRecords, ...nextBatch];
    }
}
```

```html
<!-- dataReviewGrid.html -->
<lightning-datatable
    key-field="id"
    data={visibleRecords}
    columns={columns}
    enable-infinite-loading={hasMoreRecords}
    onloadmore={handleLoadMore}
    load-more-offset={20}
    max-row-selection={1000}>
</lightning-datatable>

<template if:true={exceedsDisplayLimit}>
    <div class="slds-m-top_small slds-text-color_error">
        <lightning-icon icon-name="utility:warning" size="small"></lightning-icon>
        {totalRecordCount} total records. Displaying {visibleRecords.length} for performance.
        Remaining records will be imported without preview.
    </div>
</template>
```

---

## 🚀 Platform Events Implementation (HVPE Best Practices)

### Platform Event Definition

```xml
<!-- Import_Progress__e.object-meta.xml -->
<CustomObject xmlns="http://soap.sforce.com/2006/04/metadata">
    <eventType>HighVolume</eventType> <!-- ✅ HVPE for scale -->
    <label>Import Progress</label>
    <pluralLabel>Import Progress Events</pluralLabel>
</CustomObject>
```

### Publishing Events (Async Pattern)

```apex
public class DataImportQueueable implements Queueable {

    private String correlationId; // ✅ For traceability
    private List<SObject> recordsChunk;
    private Integer chunkNumber;
    private Integer totalChunks;

    public void execute(QueueableContext ctx) {
        Long startTime = System.now().getTime();

        try {
            // Process chunk
            List<Database.SaveResult> results = processChunk();

            // Publish progress event OUTSIDE transaction (best practice)
            publishProgressAsync(results, startTime);

            // Chain next chunk if needed
            if (chunkNumber < totalChunks) {
                System.enqueueJob(new DataImportQueueable(
                    correlationId,
                    getNextChunk(),
                    chunkNumber + 1,
                    totalChunks
                ));
            }

        } catch (Exception e) {
            publishErrorAsync(e);
        }
    }

    private void publishProgressAsync(List<Database.SaveResult> results, Long startTime) {
        Integer successCount = 0;
        Integer errorCount = 0;

        for (Database.SaveResult result : results) {
            if (result.isSuccess()) successCount++;
            else errorCount++;
        }

        Import_Progress__e event = new Import_Progress__e(
            Correlation_Id__c = this.correlationId, // ✅ Track across chunks
            Import_Id__c = this.importHistoryId,
            Chunk_Number__c = this.chunkNumber,
            Records_Processed__c = results.size(),
            Records_Successful__c = successCount,
            Records_Failed__c = errorCount,
            Processing_Time_Ms__c = System.now().getTime() - startTime,
            Status__c = 'Processing',
            Message__c = String.format('Chunk {0}/{1} complete',
                new List<Object>{chunkNumber, totalChunks})
        );

        // ✅ Async publish to avoid rollback impact
        EventBus.publishAsync(new List<Import_Progress__e>{event});
    }
}
```

### Subscribing to Events (LWC)

```javascript
// progressIndicator.js
import { LightningElement, api } from 'lwc';
import { subscribe, unsubscribe, onError } from 'lightning/empApi';

export default class ProgressIndicator extends LightningElement {
    @api correlationId; // Set by parent container

    channelName = '/event/Import_Progress__e';
    subscription = {};

    processedRecords = 0;
    totalRecords = 0;
    failedRecords = 0;

    connectedCallback() {
        this.subscribeToEvents();
        this.registerErrorListener();
    }

    disconnectedCallback() {
        this.unsubscribeFromEvents();
    }

    subscribeToEvents() {
        const messageCallback = (response) => {
            const eventPayload = response.data.payload;

            // ✅ Filter by correlation ID
            if (eventPayload.Correlation_Id__c === this.correlationId) {
                this.handleProgressUpdate(eventPayload);
            }
        };

        subscribe(this.channelName, -1, messageCallback).then(response => {
            this.subscription = response;
        });
    }

    handleProgressUpdate(payload) {
        this.processedRecords += payload.Records_Processed__c;
        this.failedRecords += payload.Records_Failed__c;

        // Update progress bar
        this.dispatchEvent(new CustomEvent('progressupdate', {
            detail: {
                processed: this.processedRecords,
                failed: this.failedRecords,
                message: payload.Message__c
            }
        }));
    }

    registerErrorListener() {
        onError(error => {
            console.error('Platform Event Error:', error);
        });
    }

    unsubscribeFromEvents() {
        unsubscribe(this.subscription);
    }
}
```

---

## 🧪 Testing Strategy (2026 Best Practices)

### Jest Tests for LWC

**Structure** (Per Salesforce recommendations):
```
lwc/
├── csvImportContainer/
│   ├── csvImportContainer.js
│   ├── csvImportContainer.html
│   └── __tests__/
│       ├── csvImportContainer.test.js
│       ├── __snapshots__/
│       │   └── csvImportContainer.test.js.snap
│       └── data/
│           └── mockApexResponses.json
```

**Best Practices Implementation**:

```javascript
// csvImportContainer.test.js
import { createElement } from 'lwc';
import CsvImportContainer from 'c/csvImportContainer';
import getCreatableObjects from '@salesforce/apex/FieldSetService.getCreatableObjects';
import { publish } from 'lightning/messageService';

// ✅ Mock Apex methods
jest.mock(
    '@salesforce/apex/FieldSetService.getCreatableObjects',
    () => ({
        default: jest.fn()
    }),
    { virtual: true }
);

// ✅ Mock Platform Events
jest.mock('lightning/empApi', () => ({
    subscribe: jest.fn(),
    unsubscribe: jest.fn(),
    onError: jest.fn()
}));

describe('c-csv-import-container', () => {

    // ✅ Cleanup between tests (best practice)
    afterEach(() => {
        while (document.body.firstChild) {
            document.body.removeChild(document.body.firstChild);
        }
        jest.clearAllMocks();
    });

    // ✅ Async testing with resolved promise
    it('loads object options on initialization', async () => {
        const mockObjects = require('./data/mockApexResponses.json').objects;
        getCreatableObjects.mockResolvedValue(mockObjects);

        const element = createElement('c-csv-import-container', {
            is: CsvImportContainer
        });
        document.body.appendChild(element);

        // ✅ Wait for DOM updates
        await Promise.resolve();

        const selector = element.shadowRoot.querySelector('c-object-field-set-selector');
        expect(selector.objectOptions).toEqual(mockObjects);
    });

    // ✅ Snapshot testing for UI consistency
    it('matches snapshot for initial state', () => {
        const element = createElement('c-csv-import-container', {
            is: CsvImportContainer
        });
        document.body.appendChild(element);

        expect(element).toMatchSnapshot();
    });

    // ✅ Error handling tests
    it('displays error when apex call fails', async () => {
        const mockError = { message: 'Network error' };
        getCreatableObjects.mockRejectedValue(mockError);

        const element = createElement('c-csv-import-container', {
            is: CsvImportContainer
        });
        document.body.appendChild(element);

        await Promise.resolve(); // Let error propagate

        const errorPanel = element.shadowRoot.querySelector('.error-message');
        expect(errorPanel).toBeTruthy();
        expect(errorPanel.textContent).toContain('Network error');
    });
});
```

### Apex Test Best Practices

```apex
@isTest
private class DataImportServiceTest {

    // ✅ Use @TestSetup for data creation (runs once per class)
    @TestSetup
    static void setupTestData() {
        // Create test accounts with field set
        List<Account> accounts = new List<Account>();
        for (Integer i = 0; i < 200; i++) {
            accounts.add(new Account(
                Name = 'Test Account ' + i,
                Industry = 'Technology'
            ));
        }
        insert accounts;
    }

    // ✅ Test USER_MODE security enforcement
    @isTest
    static void testUserModeEnforcement() {
        // Create user with limited permissions
        User limitedUser = createLimitedUser();

        System.runAs(limitedUser) {
            List<Map<String, Object>> recordMaps = createTestRecordMaps();

            DataImportService.ImportRequest request = new DataImportService.ImportRequest();
            request.objectType = 'Account';
            request.records = recordMaps;
            request.operationType = 'Insert';

            Test.startTest();
            try {
                DataImportService.processImport(JSON.serialize(request));
                Assert.fail('Expected SecurityException');
            } catch (SecurityException e) {
                Assert.isTrue(e.getMessage().contains('No create access'));
            }
            Test.stopTest();
        }
    }

    // ✅ Test large dataset with queueable
    @isTest
    static void testLargeDatasetQueueable() {
        List<Map<String, Object>> recordMaps = new List<Map<String, Object>>();

        // Create 1000 records (exceeds sync threshold)
        for (Integer i = 0; i < 1000; i++) {
            recordMaps.add(new Map<String, Object>{
                'Name' => 'Bulk Account ' + i,
                'Industry' => 'Technology'
            });
        }

        DataImportService.ImportRequest request = new DataImportService.ImportRequest();
        request.objectType = 'Account';
        request.records = recordMaps;
        request.operationType = 'Insert';
        request.allowPartialSuccess = true;

        Test.startTest();
        DataImportService.ImportResult result =
            DataImportService.processImport(JSON.serialize(request));
        Test.stopTest();

        // ✅ Verify queued
        Assert.areEqual('QUEUED', result.status);
        Assert.isNotNull(result.jobId);

        // ✅ Verify Platform Event published (in test context, check records created)
        List<Account> inserted = [SELECT Id FROM Account WHERE Name LIKE 'Bulk Account%'];
        Assert.areEqual(1000, inserted.size(), 'All records should be inserted');
    }

    // ✅ Test partial success handling
    @isTest
    static void testPartialSuccess() {
        List<Map<String, Object>> recordMaps = new List<Map<String, Object>>{
            new Map<String, Object>{'Name' => 'Valid Account'},
            new Map<String, Object>{'Name' => null}, // Will fail required field
            new Map<String, Object>{'Name' => 'Another Valid'}
        };

        DataImportService.ImportRequest request = new DataImportService.ImportRequest();
        request.objectType = 'Account';
        request.records = recordMaps;
        request.operationType = 'Insert';
        request.allowPartialSuccess = true;

        Test.startTest();
        DataImportService.ImportResult result =
            DataImportService.processImport(JSON.serialize(request));
        Test.stopTest();

        // ✅ Verify 2 successful, 1 failed
        Assert.areEqual(1, result.errors.size());
        Assert.isTrue(result.errors[0].errorMessage.contains('required'));

        List<Account> inserted = [SELECT Id FROM Account WHERE Name LIKE 'Valid%' OR Name LIKE 'Another%'];
        Assert.areEqual(2, inserted.size());
    }
}
```

---

## 🎯 Revised Implementation Roadmap

### Phase 1: Foundation (Week 1)
- [ ] Install fflib-apex-common library
- [ ] Create custom objects (CSV_Import_History__c)
- [ ] Create High Volume Platform Event (Import_Progress__e)
- [ ] Build FieldSetService using fflib patterns
- [ ] Build Selector classes with USER_MODE
- [ ] 90%+ test coverage

### Phase 2: Core Services (Week 2)
- [ ] Build DataImportService (orchestration)
- [ ] Build Domain classes (validation logic)
- [ ] Implement DataImportQueueable with Platform Events
- [ ] Build error handling utilities
- [ ] Integration tests

### Phase 3: LWC Container Components (Week 3)
- [ ] Build csvImportContainer (smart component)
- [ ] Implement Platform Event subscription
- [ ] Build progressIndicator component
- [ ] Centralized error handling (reduceErrors utility)
- [ ] Jest tests with mocks

### Phase 4: LWC Presentational Components (Week 4)
- [ ] Build objectFieldSetSelector (dumb component)
- [ ] Build csvUploadZone with Papa Parse
- [ ] Build dataReviewGrid with infinite scrolling (50 row initial load)
- [ ] Build columnMapper sub-component
- [ ] Build importConfigPanel
- [ ] Build errorViewer
- [ ] Jest tests + snapshot tests

### Phase 5: Advanced Features (Week 5)
- [ ] Implement column auto-mapping
- [ ] Add lookup matching via external IDs
- [ ] Implement duplicate detection
- [ ] Add retry failed records
- [ ] Download errors as CSV
- [ ] Bulk API 2.0 integration for 50,000+ records

### Phase 6: Polish & Deployment (Week 6)
- [ ] Performance testing (1,000, 10,000, 50,000 records)
- [ ] Security review (USER_MODE enforcement)
- [ ] Lightning App page configuration
- [ ] User documentation
- [ ] Sandbox deployment and UAT
- [ ] Production deployment

---

## 📚 Key Resources Referenced

### Official Salesforce Documentation:
- [LWC Best Practices](https://developer.salesforce.com/docs/platform/lwc/guide/get-started-best-practices.html)
- [Domain Layer Principles](https://trailhead.salesforce.com/content/learn/modules/apex_patterns_dsl/apex_patterns_dsl_learn_dl_principles)
- [Service Layer Optimization](https://trailhead.salesforce.com/content/learn/modules/apex_patterns_sl/apex_patterns_sl_learn_sl_principles)
- [Data Import Best Practices](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_data_management/lex_implementation_data_import)
- [Datatable Performance](https://developer.salesforce.com/docs/platform/lwc/guide/data-table-performance.html)
- [Secure Coding Guide Spring '26](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/secure_coding.pdf)
- [Handle Apex Errors in LWC](https://developer.salesforce.com/docs/platform/lwc/guide/apex-error-handling.html)
- [Jest Testing for LWC](https://developer.salesforce.com/docs/platform/lwc/guide/unit-testing-using-jest-create-tests.html)

### Community Resources:
- [PICKLES Framework](https://www.salesforceben.com/the-ideal-framework-for-architecting-salesforce-lightning-web-components/)
- [fflib-apex-common GitHub](https://github.com/apex-enterprise-patterns/fflib-apex-common)
- [Queueable Apex Best Practices](https://www.salesforceben.com/master-queueable-apex-when-why-and-how-to-use-it/)
- [Platform Events Explained](https://www.salesforceben.com/salesforce-platform-events/)

---

## 🔄 What Changed from Original Plan?

| Aspect | Original Plan | Revised Plan (Best Practices) |
|--------|--------------|------------------------------|
| **Security** | `Security.stripInaccessible()` | `WITH USER_MODE` + `as user` DML (Spring '26) |
| **Apex Architecture** | Custom service classes | fflib Enterprise Patterns (Selector/Domain/Service) |
| **LWC Design** | Monolithic components | PICKLES Framework (smart vs dumb separation) |
| **Datatable** | "10,000+ rows" | Max 1,000 rows, 50 initial load (per Salesforce testing) |
| **Platform Events** | Standard events | High Volume Platform Events (HVPE) with async publish |
| **Error Handling** | Custom per component | Centralized reduceErrors utility (LWC Recipes pattern) |
| **Testing** | Basic Jest tests | Snapshot testing, proper mocking, __tests__ folder structure |
| **Large Datasets** | Only Queueable | Queueable (<50K), Bulk API 2.0 (50K+) |
| **Component Communication** | Direct Apex calls | Smart containers call Apex, presentational use @api/@events |

---

## ✅ Compliance Checklist

- [x] **USER_MODE** enforcement for security (Spring '26 best practice)
- [x] **fflib Enterprise Patterns** for maintainable architecture
- [x] **PICKLES Framework** for LWC component design
- [x] **Max 1,000 rows** in datatable (Salesforce performance guidance)
- [x] **50 row initial load** with infinite scrolling
- [x] **HVPE** for Platform Events with correlation IDs
- [x] **Centralized error handling** with reduceErrors utility
- [x] **Jest snapshot testing** for UI consistency
- [x] **90%+ Apex coverage** with USER_MODE security tests
- [x] **Bulk API 2.0** for datasets >50,000 records
- [x] **Client-side CSV parsing** (Papa Parse) to avoid heap limits
- [x] **Queueable chaining** with Platform Event progress tracking

---

This revised plan aligns with official Salesforce 2026 best practices while maintaining the robust, enterprise-grade goals of the original design.
