# LWC Migration Plan: Enterprise CSV Import Platform

## 🎯 Vision
Transform the current VF-based CSV importer into a modern, scalable, enterprise-grade LWC platform capable of:
- Handling 10,000+ records per import
- Supporting inserts, updates, and upserts
- Matching lookups via external IDs
- Async processing with progress tracking
- Full audit trail and rollback capability
- Advanced validation and error handling

---

## 📐 Architecture Overview

### Component Architecture (Modular Design)

```
csvImportOrchestrator (Parent)
├── objectFieldSetSelector
│   ├── Selects SObject
│   ├── Selects Field Set
│   └── Displays field metadata
├── csvUploadManager
│   ├── File upload/drag-drop
│   ├── Client-side CSV parsing (Papa Parse)
│   ├── Data preview (first 10 rows)
│   └── Column mapping UI
├── dataGridEditor
│   ├── Lightning-datatable with inline edit
│   ├── Virtual scrolling (10,000+ rows)
│   ├── Row validation indicators
│   └── Bulk actions (add, remove, duplicate)
├── importConfigPanel
│   ├── Operation type (Insert/Update/Upsert)
│   ├── Batch size (200/500/1000)
│   ├── Allow partial success
│   ├── Duplicate detection rules
│   └── Lookup matching settings
├── importProgressTracker
│   ├── Real-time progress bar
│   ├── Records processed counter
│   ├── Success/error metrics
│   └── Platform Event subscription
└── errorResultsViewer
    ├── Failed records table
    ├── Error messages per field
    ├── Download errors as CSV
    └── Retry failed records
```

### Apex Service Layer (Separation of Concerns)

```
Services/
├── FieldSetService.cls
│   ├── getFieldSetsForObject()
│   ├── getFieldSetMetadata()
│   ├── validateFieldAccess() [FLS checks]
│   └── buildDynamicQuery()
│
├── DataImportService.cls
│   ├── validateRecords() [pre-insert validation]
│   ├── insertRecords()
│   ├── updateRecords()
│   ├── upsertRecords()
│   ├── handlePartialSuccess()
│   └── withSecurityEnforced [CRUD/FLS wrapper]
│
├── CSVParserService.cls [Server-side fallback]
│   ├── parseCSV()
│   ├── validateHeaders()
│   └── detectDelimiter()
│
├── LookupMatchingService.cls
│   ├── resolveExternalIds()
│   ├── matchRecordsByName()
│   └── buildReferenceMap()
│
├── DuplicateDetectionService.cls
│   ├── findDuplicates()
│   ├── applyMatchingRules()
│   └── getDuplicateRulesByObject()
│
└── AuditService.cls
    ├── logImportStart()
    ├── logImportComplete()
    └── createRollbackSnapshot()

Batch/
├── DataImportBatchJob.cls
│   └── Processes imports in batches (async)
│
└── ImportRollbackBatch.cls
    └── Reverts failed imports

Queueable/
└── DataImportQueueable.cls
    └── Handles chunked processing with Platform Events

Platform Events/
└── Import_Progress__e
    ├── Import_Id__c
    ├── Records_Processed__c
    ├── Records_Failed__c
    ├── Status__c
    └── Error_Message__c

Custom Objects/
└── CSV_Import_History__c
    ├── Object_Type__c
    ├── Field_Set__c
    ├── Operation_Type__c (Insert/Update/Upsert)
    ├── Total_Records__c
    ├── Successful_Records__c
    ├── Failed_Records__c
    ├── Started_Date__c
    ├── Completed_Date__c
    ├── Status__c (In Progress, Completed, Failed)
    ├── Error_Log__c (Long Text Area)
    ├── Rollback_Snapshot__c (JSON of original data)
    └── Created_By__c (Lookup to User)
```

---

## 🎨 Enhanced Features

### 1. **Client-Side CSV Parsing**
- Use Papa Parse library (included via static resource)
- Parse 10,000 rows in <1 second
- Auto-detect delimiters (comma, semicolon, tab)
- Handle encoding issues (UTF-8, Windows-1252)

### 2. **Smart Column Mapping**
```
User CSV:        Field Set:
Account Name  →  AccountName
Phone #       →  Phone
Email         →  Email__c

Auto-map by:
- Exact match
- Case-insensitive match
- Fuzzy match (Levenshtein distance)
- User override
```

### 3. **Lookup Field Support**
```apex
// Example: Account lookup by External ID
{
  "Name": "John Doe",
  "AccountId": "ACCT-12345",  // External ID
  "Account.Name": "Acme Corp" // Or by name
}

// Service resolves to Salesforce ID
LookupMatchingService.resolveExternalIds(records, fieldSetMetadata);
```

### 4. **Operation Types**
- **Insert**: Create new records only
- **Update**: Update existing (requires ID or External ID)
- **Upsert**: Insert new or update existing (external ID matching)

### 5. **Validation Framework**
```apex
// Pre-insert validation
ValidationResult result = DataImportService.validateRecords(
    records,
    fieldSetMetadata,
    new ValidationOptions(
        checkDuplicates: true,
        checkRequiredFields: true,
        checkFieldLimits: true,
        checkFLS: true
    )
);
```

### 6. **Progress Tracking**
```javascript
// LWC subscribes to Platform Event
import { subscribe } from 'lightning/empApi';

connectedCallback() {
    subscribe('/event/Import_Progress__e', -1, (event) => {
        this.updateProgress(event.data.payload);
    });
}
```

### 7. **Audit Trail & Rollback**
```apex
// Create audit record before import
CSV_Import_History__c audit = AuditService.logImportStart(
    objectType: 'Account',
    fieldSet: 'Account_Import_Fields',
    totalRecords: 1000,
    rollbackSnapshot: JSON.serialize(existingRecords) // For updates
);

// After import, log results
AuditService.logImportComplete(audit.Id, successCount, errorList);

// Rollback capability
ImportRollbackBatch.execute(audit.Id); // Deletes inserted or reverts updates
```

### 8. **Error Handling & Recovery**
- Download failed records as CSV with error messages
- Retry failed records with one click
- Field-level error indicators in data grid
- Detailed error logs in audit history

### 9. **Performance Optimizations**
- Virtual scrolling (render only visible rows)
- Chunked processing (send 200 records per Apex call)
- Platform Cache for field metadata
- Lazy loading of large datasets
- Web Worker for CSV parsing (non-blocking UI)

### 10. **Security Enhancements**
```apex
public with sharing class DataImportService {

    // Check object-level access
    public static void insertRecords(List<SObject> records) {
        String objType = records[0].getSObjectType().getDescribe().getName();

        if (!Schema.getGlobalDescribe().get(objType).getDescribe().isCreateable()) {
            throw new SecurityException('No create access to ' + objType);
        }

        // Strip inaccessible fields
        SObjectAccessDecision decision = Security.stripInaccessible(
            AccessType.CREATABLE,
            records
        );

        insert decision.getRecords();
    }
}
```

---

## 📊 Technical Specifications

### Component Specifications

#### **csvImportOrchestrator.js**
```javascript
Properties:
- selectedObject (String)
- selectedFieldSet (String)
- importId (String)
- currentStep (String) - 'select', 'upload', 'review', 'process', 'results'
- recordCount (Number)

Methods:
- handleObjectSelect()
- handleFieldSetSelect()
- handleFileUpload()
- handleColumnMapping()
- processImport()
- handleCancel()

Communication:
- Uses CustomEvent for child-parent communication
- Publishes Lightning Message Service for cross-component updates
```

#### **csvUploadManager.js**
```javascript
Properties:
- acceptedFormats (['.csv', '.txt'])
- maxFileSize (10MB)
- parsedData (Array)
- columnMappings (Object)

Methods:
- handleFileDrop()
- handleFileSelect()
- parseCSVClientSide() [Web Worker]
- detectDelimiter()
- validateHeaders()
- mapColumns()

Events:
- dataLoaded (parsedData, rowCount)
- parseError (errorMessage)
```

#### **dataGridEditor.js**
```javascript
Properties:
- columns (Array) - Dynamic based on field set
- data (Array) - Paginated/virtual scrolled
- validationErrors (Map<rowId, fieldErrors>)
- selectedRows (Array)

Methods:
- handleCellChange()
- handleInlineEdit()
- addNewRow()
- deleteRows()
- duplicateRow()
- validateRow()
- sortColumn()
- filterRows()

Features:
- Virtual scrolling via lightning-datatable
- Custom cell renderers for errors
- Keyboard navigation
- Bulk selection
```

#### **importProgressTracker.js**
```javascript
Properties:
- importId (String)
- totalRecords (Number)
- processedRecords (Number)
- successCount (Number)
- errorCount (Number)
- status (String)

Methods:
- subscribeToPlatformEvents()
- updateProgress()
- cancelImport()

UI:
- Lightning-progress-bar
- Real-time counters
- Animated status indicators
```

### Apex Class Specifications

#### **FieldSetService.cls**
```apex
@AuraEnabled(cacheable=true)
public static List<FieldSetMetadata> getFieldSetMetadata(
    String objectName,
    String fieldSetName
) {
    // Returns: label, apiName, type, required, referenceTo, externalId
}

@AuraEnabled(cacheable=true)
public static Map<String, Schema.SObjectType> getCreatableObjects() {
    // Cached for performance
}
```

#### **DataImportService.cls**
```apex
@AuraEnabled
public static ImportResult processImport(
    String importRequest // JSON payload
) {
    // Deserialize request
    ImportRequest req = (ImportRequest) JSON.deserialize(
        importRequest,
        ImportRequest.class
    );

    // For large imports, queue async processing
    if (req.records.size() > 1000) {
        String jobId = System.enqueueJob(
            new DataImportQueueable(req)
        );
        return new ImportResult(jobId, 'QUEUED');
    }

    // For small imports, process synchronously
    return processRecordsSync(req);
}

// Chunked processing with Platform Events
public class DataImportQueueable implements Queueable {
    private ImportRequest request;
    private Integer currentChunk = 0;
    private static final Integer CHUNK_SIZE = 200;

    public void execute(QueueableContext ctx) {
        // Process chunk
        List<SObject> chunk = getChunk(currentChunk);
        SaveResult[] results = processChunk(chunk);

        // Publish progress event
        publishProgress(results);

        // Queue next chunk if more records remain
        if (hasMoreChunks()) {
            System.enqueueJob(new DataImportQueueable(
                request,
                currentChunk + 1
            ));
        }
    }
}
```

#### **LookupMatchingService.cls**
```apex
public static Map<String, Id> resolveExternalIds(
    List<SObject> records,
    Map<String, FieldDefinition> fieldMetadata
) {
    // Find all lookup fields
    Map<String, String> lookupFields = extractLookupFields(fieldMetadata);

    // For each lookup field, query by external ID
    Map<String, Id> externalIdToIdMap = new Map<String, Id>();

    for (String lookupField : lookupFields.keySet()) {
        String externalIdField = lookupFields.get(lookupField);
        Set<String> externalIds = extractValues(records, lookupField);

        // Query: SELECT Id, External_Id__c FROM Account WHERE External_Id__c IN :externalIds
        Map<String, Id> resolved = queryByExternalId(
            externalIdField,
            externalIds
        );

        externalIdToIdMap.putAll(resolved);
    }

    // Replace external IDs with Salesforce IDs
    updateRecordsWithResolvedIds(records, externalIdToIdMap);

    return externalIdToIdMap;
}
```

---

## 🗂️ File Structure

```
force-app/main/default/
├── lwc/
│   ├── csvImportOrchestrator/
│   │   ├── csvImportOrchestrator.js
│   │   ├── csvImportOrchestrator.html
│   │   ├── csvImportOrchestrator.css
│   │   └── csvImportOrchestrator.js-meta.xml
│   ├── objectFieldSetSelector/
│   ├── csvUploadManager/
│   ├── dataGridEditor/
│   ├── importConfigPanel/
│   ├── importProgressTracker/
│   ├── errorResultsViewer/
│   └── sharedUtils/ [Utility functions]
│
├── classes/
│   ├── services/
│   │   ├── FieldSetService.cls
│   │   ├── FieldSetServiceTest.cls
│   │   ├── DataImportService.cls
│   │   ├── DataImportServiceTest.cls
│   │   ├── LookupMatchingService.cls
│   │   ├── LookupMatchingServiceTest.cls
│   │   ├── DuplicateDetectionService.cls
│   │   └── AuditService.cls
│   ├── batch/
│   │   ├── DataImportBatchJob.cls
│   │   └── ImportRollbackBatch.cls
│   ├── queueable/
│   │   └── DataImportQueueable.cls
│   └── models/
│       ├── ImportRequest.cls
│       ├── ImportResult.cls
│       └── ValidationResult.cls
│
├── objects/
│   └── CSV_Import_History__c/
│       ├── fields/
│       └── listViews/
│
├── platformEvents/
│   └── Import_Progress__e/
│
├── staticresources/
│   ├── papaparse.js [CSV parsing library]
│   └── csvImportStyles.css
│
├── tabs/
│   └── CSV_Import.tab
│
├── permissionsets/
│   └── CSV_Import_User.permissionset
│
└── flexipages/
    └── CSV_Import_Home.flexipage-meta.xml
```

---

## 🧪 Testing Strategy

### Jest Tests (LWC)
```javascript
// csvImportOrchestrator.test.js
describe('csvImportOrchestrator', () => {
    it('should navigate through wizard steps', async () => {});
    it('should handle file upload', async () => {});
    it('should display validation errors', async () => {});
    it('should subscribe to progress events', async () => {});
});

// csvUploadManager.test.js
describe('csvUploadManager', () => {
    it('should parse valid CSV', async () => {});
    it('should handle malformed CSV', async () => {});
    it('should detect delimiter automatically', async () => {});
    it('should map columns correctly', async () => {});
});

// dataGridEditor.test.js
describe('dataGridEditor', () => {
    it('should render virtual scrolled table', async () => {});
    it('should handle inline edits', async () => {});
    it('should validate cell values', async () => {});
    it('should add/remove rows', async () => {});
});
```

### Apex Tests (90%+ coverage)
```apex
@isTest
private class FieldSetServiceTest {
    @isTest
    static void testGetFieldSetMetadata() {
        // Test field set retrieval
        // Test FLS checks
        // Test caching
    }
}

@isTest
private class DataImportServiceTest {
    @isTest
    static void testInsertRecords() {}

    @isTest
    static void testUpdateRecords() {}

    @isTest
    static void testUpsertRecords() {}

    @isTest
    static void testPartialSuccess() {}

    @isTest
    static void testSecurityEnforcement() {}

    @isTest
    static void testLargeDataset() {
        // Test with 10,000 records
    }
}

@isTest
private class LookupMatchingServiceTest {
    @isTest
    static void testResolveExternalIds() {}

    @isTest
    static void testUnmatchedLookups() {}
}

@isTest
private class DataImportQueueableTest {
    @isTest
    static void testChunkedProcessing() {}

    @isTest
    static void testPlatformEventPublish() {}
}
```

---

## 📋 Implementation Phases

### Phase 1: Foundation (Week 1)
- [ ] Create custom objects (CSV_Import_History__c)
- [ ] Create platform events (Import_Progress__e)
- [ ] Build FieldSetService with caching
- [ ] Build DataImportService core (insert only)
- [ ] Write Apex tests for services

### Phase 2: Core LWC Components (Week 2)
- [ ] Build csvImportOrchestrator (wizard shell)
- [ ] Build objectFieldSetSelector
- [ ] Build csvUploadManager (client-side parsing)
- [ ] Build dataGridEditor (lightning-datatable)
- [ ] Wire components together

### Phase 3: Advanced Processing (Week 3)
- [ ] Implement DataImportQueueable for chunking
- [ ] Add Platform Event publishing
- [ ] Build importProgressTracker component
- [ ] Implement update/upsert operations
- [ ] Add AuditService logging

### Phase 4: Enhanced Features (Week 4)
- [ ] Build LookupMatchingService
- [ ] Add column mapping UI
- [ ] Implement DuplicateDetectionService
- [ ] Build errorResultsViewer component
- [ ] Add retry failed records functionality

### Phase 5: Polish & Testing (Week 5)
- [ ] Write comprehensive Jest tests
- [ ] Performance testing (10,000+ records)
- [ ] Security review (FLS/CRUD enforcement)
- [ ] Documentation and user guide
- [ ] Permission sets and deployment package

### Phase 6: Migration & Rollout (Week 6)
- [ ] Data migration scripts (if needed)
- [ ] Create Lightning App page
- [ ] Deploy to sandbox
- [ ] User acceptance testing
- [ ] Production deployment
- [ ] Deprecate old VF pages

---

## 🔒 Security Considerations

1. **CRUD Enforcement**
   ```apex
   if (!Schema.getGlobalDescribe().get(objectType).getDescribe().isCreateable()) {
       throw new SecurityException('Insufficient privileges');
   }
   ```

2. **FLS Enforcement**
   ```apex
   SObjectAccessDecision decision = Security.stripInaccessible(
       AccessType.CREATABLE,
       records
   );
   ```

3. **Sharing Rules**
   ```apex
   public with sharing class DataImportService { }
   ```

4. **File Size Limits**
   - Max file size: 10MB (configurable)
   - Client-side validation before upload
   - Server-side validation as fallback

5. **Permission Set Required**
   - Custom permission: "CSV_Import_User"
   - Granular permissions per object type

---

## 🚀 Performance Targets

| Metric | Target | Strategy |
|--------|--------|----------|
| Parse 10,000 rows | <3 seconds | Client-side parsing (Papa Parse) |
| Render data table | <1 second | Virtual scrolling |
| Insert 1,000 records | <5 seconds | Chunked Apex processing |
| Insert 10,000 records | <60 seconds | Queueable with progress events |
| UI responsiveness | No blocking | Web Workers for parsing |
| Memory footprint | <50MB | Pagination + virtual scrolling |

---

## 📈 Monitoring & Analytics

### Custom Metrics to Track
```apex
// Platform Event for analytics
Import_Analytics__e event = new Import_Analytics__e(
    User_Id__c = UserInfo.getUserId(),
    Object_Type__c = 'Account',
    Record_Count__c = 1000,
    Processing_Time_Ms__c = 4523,
    Success_Rate__c = 98.5,
    Error_Types__c = 'REQUIRED_FIELD_MISSING,INVALID_EMAIL'
);
EventBus.publish(event);
```

### Dashboards
- Import volume by object type
- Success rate trends
- Average processing time
- Most common errors
- Peak usage times

---

## 🎁 Bonus Features (Future Enhancements)

1. **Scheduled Imports**
   - Upload CSV to trigger on schedule
   - Email notification on completion

2. **Template Library**
   - Save field set configurations
   - Share templates across users

3. **Data Transformation Rules**
   - Formula-based transformations
   - Concatenation, splitting, case conversion

4. **Approval Workflow**
   - Require approval before large imports
   - Review before insert

5. **Integration with External Systems**
   - Import from Google Sheets
   - Import from API endpoints

6. **Machine Learning**
   - Auto-detect field mappings from historical imports
   - Suggest duplicate matches

---

## 💡 Decision Log

### Why LWC over VF?
- No view state limits
- Better performance (client-side processing)
- Modern UX patterns
- Mobile-ready
- Salesforce's strategic direction

### Why Queueable over Batch?
- More flexibility for chaining
- Can publish Platform Events mid-execution
- Better for <50,000 records
- Use Batch for rollback operations (large deletes)

### Why Platform Events over Streaming API?
- Decoupled architecture
- Easier to test
- No authentication complexity
- Built-in retry mechanism

### Why Client-Side CSV Parsing?
- Faster (no server round-trip)
- No heap limit issues
- Better UX (immediate feedback)
- Reduces Apex CPU time

---

## 📚 Dependencies

- **Papa Parse** (MIT License) - CSV parsing library
  - Add as Static Resource
  - ~100KB minified
  - Handles edge cases (quotes, escaping)

- **Lightning Datatable** (Salesforce)
  - Built-in virtual scrolling
  - Inline editing support

---

## 🎯 Success Criteria

- [ ] Can import 10,000 records without errors
- [ ] Processing time <1 minute for 5,000 records
- [ ] 90%+ Apex test coverage
- [ ] 80%+ Jest test coverage
- [ ] Zero view state errors
- [ ] Full FLS/CRUD enforcement
- [ ] Positive user feedback (>4.5/5 rating)
- [ ] <5% error rate in production

---

## 📞 Support & Documentation

- User Guide (with screenshots)
- Admin Guide (field set setup)
- Developer Guide (API documentation)
- Video tutorials
- Error message catalog
- FAQ section

---

This plan provides a world-class CSV import platform that scales to enterprise needs while maintaining excellent UX and security.
