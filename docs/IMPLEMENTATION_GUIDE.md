# Implementation Guide: LWC CSV Import Platform

## 🚀 Quick Start

This guide provides code templates and step-by-step instructions to build the robust LWC CSV import platform.

---

## Phase 1: Foundation Setup

### Step 1.1: Create Custom Object

**File**: `force-app/main/default/objects/CSV_Import_History__c/CSV_Import_History__c.object-meta.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<CustomObject xmlns="http://soap.sforce.com/2006/04/metadata">
    <label>CSV Import History</label>
    <pluralLabel>CSV Import History</pluralLabel>
    <nameField>
        <label>Import Number</label>
        <type>AutoNumber</type>
        <displayFormat>IMP-{00000}</displayFormat>
    </nameField>
    <deploymentStatus>Deployed</deploymentStatus>
    <sharingModel>Private</sharingModel>
    <enableActivities>true</enableActivities>
    <enableReports>true</enableReports>
</CustomObject>
```

**Fields to create**:
```xml
<!-- Object_Type__c -->
<CustomField xmlns="http://soap.sforce.com/2006/04/metadata">
    <fullName>Object_Type__c</fullName>
    <label>Object Type</label>
    <type>Text</type>
    <length>255</length>
    <required>true</required>
</CustomField>

<!-- Field_Set__c -->
<CustomField xmlns="http://soap.sforce.com/2006/04/metadata">
    <fullName>Field_Set__c</fullName>
    <label>Field Set</label>
    <type>Text</type>
    <length>255</length>
</CustomField>

<!-- Operation_Type__c -->
<CustomField xmlns="http://soap.sforce.com/2006/04/metadata">
    <fullName>Operation_Type__c</fullName>
    <label>Operation Type</label>
    <type>Picklist</type>
    <valueSet>
        <valueSetDefinition>
            <value><fullName>Insert</fullName><default>true</default></value>
            <value><fullName>Update</fullName></value>
            <value><fullName>Upsert</fullName></value>
        </valueSetDefinition>
    </valueSet>
</CustomField>

<!-- Total_Records__c -->
<CustomField xmlns="http://soap.sforce.com/2006/04/metadata">
    <fullName>Total_Records__c</fullName>
    <label>Total Records</label>
    <type>Number</type>
    <precision>18</precision>
    <scale>0</scale>
</CustomField>

<!-- Successful_Records__c -->
<CustomField xmlns="http://soap.sforce.com/2006/04/metadata">
    <fullName>Successful_Records__c</fullName>
    <label>Successful Records</label>
    <type>Number</type>
    <precision>18</precision>
    <scale>0</scale>
</CustomField>

<!-- Failed_Records__c -->
<CustomField xmlns="http://soap.sforce.com/2006/04/metadata">
    <fullName>Failed_Records__c</fullName>
    <label>Failed Records</label>
    <type>Number</type>
    <precision>18</precision>
    <scale>0</scale>
</CustomField>

<!-- Status__c -->
<CustomField xmlns="http://soap.sforce.com/2006/04/metadata">
    <fullName>Status__c</fullName>
    <label>Status</label>
    <type>Picklist</type>
    <valueSet>
        <valueSetDefinition>
            <value><fullName>Queued</fullName></value>
            <value><fullName>In Progress</fullName><default>true</default></value>
            <value><fullName>Completed</fullName></value>
            <value><fullName>Failed</fullName></value>
            <value><fullName>Cancelled</fullName></value>
        </valueSetDefinition>
    </valueSet>
</CustomField>

<!-- Error_Log__c -->
<CustomField xmlns="http://soap.sforce.com/2006/04/metadata">
    <fullName>Error_Log__c</fullName>
    <label>Error Log</label>
    <type>LongTextArea</type>
    <length>131072</length>
    <visibleLines>10</visibleLines>
</CustomField>

<!-- Processing_Time_Ms__c -->
<CustomField xmlns="http://soap.sforce.com/2006/04/metadata">
    <fullName>Processing_Time_Ms__c</fullName>
    <label>Processing Time (ms)</label>
    <type>Number</type>
    <precision>18</precision>
    <scale>0</scale>
</CustomField>
```

### Step 1.2: Create Platform Event

**File**: `force-app/main/default/objects/Import_Progress__e/Import_Progress__e.object-meta.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<CustomObject xmlns="http://soap.sforce.com/2006/04/metadata">
    <label>Import Progress</label>
    <pluralLabel>Import Progress</pluralLabel>
    <eventType>HighVolume</eventType>
    <deploymentStatus>Deployed</deploymentStatus>
</CustomObject>
```

**Fields**:
```xml
<!-- Import_Id__c -->
<CustomField xmlns="http://soap.sforce.com/2006/04/metadata">
    <fullName>Import_Id__c</fullName>
    <label>Import Id</label>
    <type>Text</type>
    <length>18</length>
    <required>true</required>
</CustomField>

<!-- Records_Processed__c -->
<CustomField xmlns="http://soap.sforce.com/2006/04/metadata">
    <fullName>Records_Processed__c</fullName>
    <label>Records Processed</label>
    <type>Number</type>
    <precision>18</precision>
    <scale>0</scale>
</CustomField>

<!-- Records_Failed__c -->
<CustomField xmlns="http://soap.sforce.com/2006/04/metadata">
    <fullName>Records_Failed__c</fullName>
    <label>Records Failed</label>
    <type>Number</type>
    <precision>18</precision>
    <scale>0</scale>
</CustomField>

<!-- Status__c -->
<CustomField xmlns="http://soap.sforce.com/2006/04/metadata">
    <fullName>Status__c</fullName>
    <label>Status</label>
    <type>Text</type>
    <length>50</length>
</CustomField>

<!-- Message__c -->
<CustomField xmlns="http://soap.sforce.com/2006/04/metadata">
    <fullName>Message__c</fullName>
    <label>Message</label>
    <type>Text</type>
    <length>255</length>
</CustomField>
```

### Step 1.3: Create FieldSetService

**File**: `force-app/main/default/classes/FieldSetService.cls`

```apex
public with sharing class FieldSetService {

    private static Map<String, Map<String, List<FieldMetadata>>> fieldSetCache =
        new Map<String, Map<String, List<FieldMetadata>>>();

    /**
     * Get all creatable objects
     */
    @AuraEnabled(cacheable=true)
    public static List<ObjectOption> getCreatableObjects() {
        List<ObjectOption> options = new List<ObjectOption>();

        for (Schema.SObjectType objType : Schema.getGlobalDescribe().values()) {
            Schema.DescribeSObjectResult objDesc = objType.getDescribe();

            if (objDesc.isCreateable() && !objDesc.isCustomSetting()) {
                options.add(new ObjectOption(
                    objDesc.getLabel(),
                    objDesc.getName()
                ));
            }
        }

        options.sort();
        return options;
    }

    /**
     * Get field sets for an object
     */
    @AuraEnabled(cacheable=true)
    public static List<FieldSetOption> getFieldSetsForObject(String objectName) {
        List<FieldSetOption> options = new List<FieldSetOption>();

        Schema.SObjectType objType = Schema.getGlobalDescribe().get(objectName);
        if (objType == null) {
            throw new AuraHandledException('Object not found: ' + objectName);
        }

        Schema.DescribeSObjectResult objDesc = objType.getDescribe();
        Map<String, Schema.FieldSet> fieldSets = objDesc.fieldSets.getMap();

        // Add "All Fields" option
        options.add(new FieldSetOption('All Creatable Fields', '__ALL__'));

        for (Schema.FieldSet fs : fieldSets.values()) {
            options.add(new FieldSetOption(
                fs.getLabel(),
                fs.getName()
            ));
        }

        return options;
    }

    /**
     * Get field metadata for a field set
     */
    @AuraEnabled(cacheable=true)
    public static List<FieldMetadata> getFieldSetMetadata(
        String objectName,
        String fieldSetName
    ) {
        // Check cache
        String cacheKey = objectName + '.' + fieldSetName;
        if (fieldSetCache.containsKey(objectName) &&
            fieldSetCache.get(objectName).containsKey(fieldSetName)) {
            return fieldSetCache.get(objectName).get(fieldSetName);
        }

        List<FieldMetadata> fields = new List<FieldMetadata>();
        Schema.SObjectType objType = Schema.getGlobalDescribe().get(objectName);

        if (objType == null) {
            throw new AuraHandledException('Object not found: ' + objectName);
        }

        Schema.DescribeSObjectResult objDesc = objType.getDescribe();

        if (fieldSetName == '__ALL__') {
            // Get all creatable fields
            fields = getAllCreatableFields(objDesc);
        } else {
            // Get field set members
            Schema.FieldSet fieldSet = objDesc.fieldSets.getMap().get(fieldSetName);
            if (fieldSet == null) {
                throw new AuraHandledException('Field set not found: ' + fieldSetName);
            }
            fields = getFieldSetFields(fieldSet);
        }

        // Cache results
        if (!fieldSetCache.containsKey(objectName)) {
            fieldSetCache.put(objectName, new Map<String, List<FieldMetadata>>());
        }
        fieldSetCache.get(objectName).put(fieldSetName, fields);

        return fields;
    }

    /**
     * Get all creatable fields for an object
     */
    private static List<FieldMetadata> getAllCreatableFields(
        Schema.DescribeSObjectResult objDesc
    ) {
        List<FieldMetadata> fields = new List<FieldMetadata>();

        for (Schema.SObjectField field : objDesc.fields.getMap().values()) {
            Schema.DescribeFieldResult fieldDesc = field.getDescribe();

            if (fieldDesc.isCreateable() && !fieldDesc.isCalculated()) {
                fields.add(createFieldMetadata(fieldDesc));
            }
        }

        return fields;
    }

    /**
     * Get fields from a field set
     */
    private static List<FieldMetadata> getFieldSetFields(Schema.FieldSet fieldSet) {
        List<FieldMetadata> fields = new List<FieldMetadata>();

        for (Schema.FieldSetMember member : fieldSet.getFields()) {
            fields.add(new FieldMetadata(
                member.getLabel(),
                member.getFieldPath(),
                String.valueOf(member.getType()),
                member.getRequired() || member.getDBRequired(),
                isReferenceField(member.getType()),
                null, // referenceTo will be populated if reference
                false // Not external ID by default
            ));
        }

        return fields;
    }

    /**
     * Create field metadata from describe
     */
    private static FieldMetadata createFieldMetadata(
        Schema.DescribeFieldResult fieldDesc
    ) {
        return new FieldMetadata(
            fieldDesc.getLabel(),
            fieldDesc.getName(),
            String.valueOf(fieldDesc.getType()),
            !fieldDesc.isNillable(),
            fieldDesc.getType() == Schema.DisplayType.REFERENCE,
            fieldDesc.getType() == Schema.DisplayType.REFERENCE ?
                getReferenceTo(fieldDesc) : null,
            fieldDesc.isExternalId()
        );
    }

    /**
     * Check if field is a reference type
     */
    private static Boolean isReferenceField(Schema.DisplayType fieldType) {
        return fieldType == Schema.DisplayType.REFERENCE;
    }

    /**
     * Get reference target object
     */
    private static String getReferenceTo(Schema.DescribeFieldResult fieldDesc) {
        List<Schema.SObjectType> refs = fieldDesc.getReferenceTo();
        return refs.isEmpty() ? null : refs[0].getDescribe().getName();
    }

    /**
     * Wrapper classes for LWC
     */
    public class ObjectOption implements Comparable {
        @AuraEnabled public String label { get; set; }
        @AuraEnabled public String value { get; set; }

        public ObjectOption(String label, String value) {
            this.label = label;
            this.value = value;
        }

        public Integer compareTo(Object other) {
            ObjectOption otherOption = (ObjectOption) other;
            return this.label.compareTo(otherOption.label);
        }
    }

    public class FieldSetOption {
        @AuraEnabled public String label { get; set; }
        @AuraEnabled public String value { get; set; }

        public FieldSetOption(String label, String value) {
            this.label = label;
            this.value = value;
        }
    }

    public class FieldMetadata {
        @AuraEnabled public String label { get; set; }
        @AuraEnabled public String apiName { get; set; }
        @AuraEnabled public String type { get; set; }
        @AuraEnabled public Boolean required { get; set; }
        @AuraEnabled public Boolean isReference { get; set; }
        @AuraEnabled public String referenceTo { get; set; }
        @AuraEnabled public Boolean isExternalId { get; set; }

        public FieldMetadata(
            String label,
            String apiName,
            String type,
            Boolean required,
            Boolean isReference,
            String referenceTo,
            Boolean isExternalId
        ) {
            this.label = label;
            this.apiName = apiName;
            this.type = type;
            this.required = required;
            this.isReference = isReference;
            this.referenceTo = referenceTo;
            this.isExternalId = isExternalId;
        }
    }
}
```

### Step 1.4: Create DataImportService Core

**File**: `force-app/main/default/classes/DataImportService.cls`

```apex
public with sharing class DataImportService {

    private static final Integer SYNC_THRESHOLD = 200;
    private static final Integer CHUNK_SIZE = 200;

    /**
     * Main entry point for imports
     */
    @AuraEnabled
    public static ImportResult processImport(String importRequestJson) {
        try {
            ImportRequest request = (ImportRequest) JSON.deserialize(
                importRequestJson,
                ImportRequest.class
            );

            // Create audit record
            CSV_Import_History__c audit = createAuditRecord(request);
            insert audit;

            // Decide sync vs async
            if (request.records.size() <= SYNC_THRESHOLD) {
                return processSynchronous(request, audit.Id);
            } else {
                return processAsynchronous(request, audit.Id);
            }

        } catch (Exception e) {
            throw new AuraHandledException(e.getMessage());
        }
    }

    /**
     * Synchronous processing for small imports
     */
    private static ImportResult processSynchronous(
        ImportRequest request,
        Id auditId
    ) {
        Long startTime = System.now().getTime();

        // Convert maps to SObjects
        List<SObject> records = convertToSObjects(
            request.records,
            request.objectType,
            request.fieldMetadata
        );

        // Execute operation
        List<SaveResult> results;
        if (request.operationType == 'Insert') {
            results = insertRecords(records, request.allowPartialSuccess);
        } else if (request.operationType == 'Update') {
            results = updateRecords(records, request.allowPartialSuccess);
        } else {
            results = upsertRecords(
                records,
                request.externalIdField,
                request.allowPartialSuccess
            );
        }

        // Update audit
        updateAuditRecord(auditId, results, startTime);

        // Return results
        return buildImportResult(auditId, results, 'COMPLETED');
    }

    /**
     * Asynchronous processing for large imports
     */
    private static ImportResult processAsynchronous(
        ImportRequest request,
        Id auditId
    ) {
        // Queue job
        Id jobId = System.enqueueJob(new DataImportQueueable(request, auditId));

        return new ImportResult(
            auditId,
            jobId,
            'QUEUED',
            'Processing ' + request.records.size() + ' records asynchronously',
            null
        );
    }

    /**
     * Insert records with security enforcement
     */
    @TestVisible
    private static List<SaveResult> insertRecords(
        List<SObject> records,
        Boolean allowPartialSuccess
    ) {
        // Check CRUD
        String objectType = records[0].getSObjectType().getDescribe().getName();
        if (!Schema.getGlobalDescribe().get(objectType).getDescribe().isCreateable()) {
            throw new SecurityException('No create access to ' + objectType);
        }

        // Strip inaccessible fields
        SObjectAccessDecision decision = Security.stripInaccessible(
            AccessType.CREATABLE,
            records
        );

        // Insert
        List<Database.SaveResult> results = Database.insert(
            decision.getRecords(),
            allowPartialSuccess
        );

        // Convert to wrapper
        return convertSaveResults(results);
    }

    /**
     * Update records with security enforcement
     */
    @TestVisible
    private static List<SaveResult> updateRecords(
        List<SObject> records,
        Boolean allowPartialSuccess
    ) {
        // Check CRUD
        String objectType = records[0].getSObjectType().getDescribe().getName();
        if (!Schema.getGlobalDescribe().get(objectType).getDescribe().isUpdateable()) {
            throw new SecurityException('No update access to ' + objectType);
        }

        // Strip inaccessible fields
        SObjectAccessDecision decision = Security.stripInaccessible(
            AccessType.UPDATABLE,
            records
        );

        // Update
        List<Database.SaveResult> results = Database.update(
            decision.getRecords(),
            allowPartialSuccess
        );

        return convertSaveResults(results);
    }

    /**
     * Upsert records with security enforcement
     */
    @TestVisible
    private static List<SaveResult> upsertRecords(
        List<SObject> records,
        String externalIdField,
        Boolean allowPartialSuccess
    ) {
        // Check CRUD
        String objectType = records[0].getSObjectType().getDescribe().getName();
        Schema.DescribeSObjectResult objDesc =
            Schema.getGlobalDescribe().get(objectType).getDescribe();

        if (!objDesc.isCreateable() || !objDesc.isUpdateable()) {
            throw new SecurityException('Insufficient privileges for upsert on ' + objectType);
        }

        // Get external ID field
        Schema.SObjectField extIdField = objDesc.fields.getMap().get(externalIdField);

        // Upsert
        List<Database.UpsertResult> upsertResults = Database.upsert(
            records,
            extIdField,
            allowPartialSuccess
        );

        return convertUpsertResults(upsertResults);
    }

    /**
     * Convert request records to SObjects
     */
    private static List<SObject> convertToSObjects(
        List<Map<String, Object>> recordMaps,
        String objectType,
        Map<String, FieldSetService.FieldMetadata> fieldMetadata
    ) {
        List<SObject> records = new List<SObject>();
        Schema.SObjectType sObjType = Schema.getGlobalDescribe().get(objectType);

        for (Map<String, Object> recordMap : recordMaps) {
            SObject record = sObjType.newSObject();

            for (String fieldName : recordMap.keySet()) {
                Object value = recordMap.get(fieldName);
                if (value != null && String.valueOf(value).trim() != '') {
                    // Type conversion
                    FieldSetService.FieldMetadata fieldMeta = fieldMetadata.get(fieldName);
                    Object convertedValue = convertValue(value, fieldMeta);
                    record.put(fieldName, convertedValue);
                }
            }

            records.add(record);
        }

        return records;
    }

    /**
     * Convert value based on field type
     */
    private static Object convertValue(
        Object value,
        FieldSetService.FieldMetadata fieldMeta
    ) {
        if (value == null) return null;

        String strValue = String.valueOf(value).trim();
        if (String.isBlank(strValue)) return null;

        try {
            switch on fieldMeta.type {
                when 'DATE' {
                    return Date.valueOf(strValue);
                }
                when 'DATETIME' {
                    return Datetime.valueOf(strValue);
                }
                when 'INTEGER' {
                    return Integer.valueOf(strValue);
                }
                when 'DOUBLE', 'CURRENCY', 'PERCENT' {
                    return Decimal.valueOf(strValue);
                }
                when 'BOOLEAN' {
                    return Boolean.valueOf(strValue);
                }
                when else {
                    return strValue;
                }
            }
        } catch (Exception e) {
            throw new ConversionException(
                'Invalid value "' + strValue + '" for field ' +
                fieldMeta.apiName + ' (type: ' + fieldMeta.type + ')'
            );
        }
    }

    /**
     * Create audit record
     */
    private static CSV_Import_History__c createAuditRecord(ImportRequest request) {
        return new CSV_Import_History__c(
            Object_Type__c = request.objectType,
            Field_Set__c = request.fieldSetName,
            Operation_Type__c = request.operationType,
            Total_Records__c = request.records.size(),
            Status__c = 'In Progress'
        );
    }

    /**
     * Update audit record with results
     */
    private static void updateAuditRecord(
        Id auditId,
        List<SaveResult> results,
        Long startTime
    ) {
        Integer successCount = 0;
        Integer errorCount = 0;
        List<String> errors = new List<String>();

        for (SaveResult result : results) {
            if (result.success) {
                successCount++;
            } else {
                errorCount++;
                errors.add(result.errorMessage);
            }
        }

        update new CSV_Import_History__c(
            Id = auditId,
            Successful_Records__c = successCount,
            Failed_Records__c = errorCount,
            Status__c = errorCount == 0 ? 'Completed' : 'Completed with Errors',
            Error_Log__c = String.join(errors, '\n'),
            Processing_Time_Ms__c = System.now().getTime() - startTime
        );
    }

    /**
     * Build import result
     */
    private static ImportResult buildImportResult(
        Id auditId,
        List<SaveResult> results,
        String status
    ) {
        Integer successCount = 0;
        List<RecordError> errors = new List<RecordError>();

        for (Integer i = 0; i < results.size(); i++) {
            SaveResult result = results[i];
            if (result.success) {
                successCount++;
            } else {
                errors.add(new RecordError(i, result.errorMessage));
            }
        }

        return new ImportResult(
            auditId,
            null,
            status,
            successCount + ' records processed successfully',
            errors
        );
    }

    /**
     * Convert Database.SaveResult to wrapper
     */
    private static List<SaveResult> convertSaveResults(
        List<Database.SaveResult> dbResults
    ) {
        List<SaveResult> results = new List<SaveResult>();

        for (Database.SaveResult dbResult : dbResults) {
            String errorMsg = null;
            if (!dbResult.isSuccess()) {
                List<String> errors = new List<String>();
                for (Database.Error err : dbResult.getErrors()) {
                    errors.add(err.getMessage());
                }
                errorMsg = String.join(errors, '; ');
            }

            results.add(new SaveResult(
                dbResult.isSuccess(),
                dbResult.getId(),
                errorMsg
            ));
        }

        return results;
    }

    /**
     * Convert Database.UpsertResult to wrapper
     */
    private static List<SaveResult> convertUpsertResults(
        List<Database.UpsertResult> dbResults
    ) {
        List<SaveResult> results = new List<SaveResult>();

        for (Database.UpsertResult dbResult : dbResults) {
            String errorMsg = null;
            if (!dbResult.isSuccess()) {
                List<String> errors = new List<String>();
                for (Database.Error err : dbResult.getErrors()) {
                    errors.add(err.getMessage());
                }
                errorMsg = String.join(errors, '; ');
            }

            results.add(new SaveResult(
                dbResult.isSuccess(),
                dbResult.getId(),
                errorMsg
            ));
        }

        return results;
    }

    /**
     * Wrapper classes
     */
    public class ImportRequest {
        public String objectType;
        public String fieldSetName;
        public String operationType; // Insert, Update, Upsert
        public List<Map<String, Object>> records;
        public Map<String, FieldSetService.FieldMetadata> fieldMetadata;
        public Boolean allowPartialSuccess;
        public String externalIdField; // For upsert
    }

    public class ImportResult {
        @AuraEnabled public Id auditId { get; set; }
        @AuraEnabled public Id jobId { get; set; }
        @AuraEnabled public String status { get; set; }
        @AuraEnabled public String message { get; set; }
        @AuraEnabled public List<RecordError> errors { get; set; }

        public ImportResult(
            Id auditId,
            Id jobId,
            String status,
            String message,
            List<RecordError> errors
        ) {
            this.auditId = auditId;
            this.jobId = jobId;
            this.status = status;
            this.message = message;
            this.errors = errors;
        }
    }

    public class SaveResult {
        public Boolean success;
        public Id recordId;
        public String errorMessage;

        public SaveResult(Boolean success, Id recordId, String errorMessage) {
            this.success = success;
            this.recordId = recordId;
            this.errorMessage = errorMessage;
        }
    }

    public class RecordError {
        @AuraEnabled public Integer rowIndex { get; set; }
        @AuraEnabled public String errorMessage { get; set; }

        public RecordError(Integer rowIndex, String errorMessage) {
            this.rowIndex = rowIndex;
            this.errorMessage = errorMessage;
        }
    }

    public class ConversionException extends Exception {}
}
```

---

## Phase 2: Core LWC Components

### Step 2.1: Create Main Orchestrator

**File**: `force-app/main/default/lwc/csvImportOrchestrator/csvImportOrchestrator.js`

```javascript
import { LightningElement, track } from 'lwc';

export default class CsvImportOrchestrator extends LightningElement {
    @track selectedObject;
    @track selectedFieldSet;
    @track fieldMetadata = [];
    @track currentStep = 'select'; // select, upload, review, process, results
    @track importResult;

    // Step indicators
    get isSelectStep() {
        return this.currentStep === 'select';
    }

    get isUploadStep() {
        return this.currentStep === 'upload';
    }

    get isReviewStep() {
        return this.currentStep === 'review';
    }

    get isResultsStep() {
        return this.currentStep === 'results';
    }

    // Handle object and field set selection
    handleObjectFieldSetSelected(event) {
        this.selectedObject = event.detail.objectName;
        this.selectedFieldSet = event.detail.fieldSetName;
        this.fieldMetadata = event.detail.fieldMetadata;
        this.currentStep = 'upload';
    }

    // Handle file uploaded and parsed
    handleDataLoaded(event) {
        this.parsedRecords = event.detail.records;
        this.currentStep = 'review';
    }

    // Handle import initiated
    handleImportStart(event) {
        this.importConfig = event.detail.config;
        this.currentStep = 'process';
        // DataGridEditor will handle the actual import
    }

    // Handle import completed
    handleImportComplete(event) {
        this.importResult = event.detail.result;
        this.currentStep = 'results';
    }

    // Navigation
    handleBack() {
        if (this.currentStep === 'upload') {
            this.currentStep = 'select';
        } else if (this.currentStep === 'review') {
            this.currentStep = 'upload';
        }
    }

    handleStartOver() {
        this.currentStep = 'select';
        this.selectedObject = null;
        this.selectedFieldSet = null;
        this.fieldMetadata = [];
        this.parsedRecords = null;
        this.importResult = null;
    }
}
```

**File**: `force-app/main/default/lwc/csvImportOrchestrator/csvImportOrchestrator.html`

```html
<template>
    <lightning-card title="CSV Import Wizard">

        <!-- Progress Indicator -->
        <div class="slds-m-around_medium">
            <lightning-progress-indicator current-step={currentStep} type="path" variant="base">
                <lightning-progress-step label="Select Object" value="select"></lightning-progress-step>
                <lightning-progress-step label="Upload Data" value="upload"></lightning-progress-step>
                <lightning-progress-step label="Review & Import" value="review"></lightning-progress-step>
                <lightning-progress-step label="Results" value="results"></lightning-progress-step>
            </lightning-progress-indicator>
        </div>

        <!-- Step 1: Object & Field Set Selection -->
        <template if:true={isSelectStep}>
            <c-object-field-set-selector
                onobjectfieldsetselected={handleObjectFieldSetSelected}>
            </c-object-field-set-selector>
        </template>

        <!-- Step 2: File Upload -->
        <template if:true={isUploadStep}>
            <c-csv-upload-manager
                object-name={selectedObject}
                field-metadata={fieldMetadata}
                ondataloaded={handleDataLoaded}
                onback={handleBack}>
            </c-csv-upload-manager>
        </template>

        <!-- Step 3: Review & Edit Data -->
        <template if:true={isReviewStep}>
            <c-data-grid-editor
                object-name={selectedObject}
                field-metadata={fieldMetadata}
                records={parsedRecords}
                onimportstart={handleImportStart}
                onimportcomplete={handleImportComplete}
                onback={handleBack}>
            </c-data-grid-editor>
        </template>

        <!-- Step 4: Results -->
        <template if:true={isResultsStep}>
            <c-error-results-viewer
                import-result={importResult}
                onstartover={handleStartOver}>
            </c-error-results-viewer>
        </template>

    </lightning-card>
</template>
```

**File**: `force-app/main/default/lwc/csvImportOrchestrator/csvImportOrchestrator.js-meta.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>59.0</apiVersion>
    <isExposed>true</isExposed>
    <targets>
        <target>lightning__AppPage</target>
        <target>lightning__HomePage</target>
        <target>lightning__Tab</target>
    </targets>
</LightningComponentBundle>
```

---

## Next Steps

I've created comprehensive documentation with:

1. **Full migration plan** (`LWC_MIGRATION_PLAN.md`) - Complete architecture and design
2. **Implementation guide** (`IMPLEMENTATION_GUIDE.md`) - Step-by-step code templates

The implementation is structured in 6 phases over ~6 weeks:
- Phase 1: Foundation (custom objects, platform events, core services)
- Phase 2: Core LWC components (wizard, selectors, upload)
- Phase 3: Advanced processing (async, chunking, progress tracking)
- Phase 4: Enhanced features (lookups, validation, audit)
- Phase 5: Testing & polish
- Phase 6: Migration & deployment

Would you like me to:
1. **Start implementing Phase 1** (Foundation) - Create the custom objects and core Apex services?
2. **Create more component templates** (remaining LWC components)?
3. **Set up the development environment** (create scratch org, deploy initial structure)?
4. **Jump to a specific feature** you want to prioritize?

This approach gives you an enterprise-grade solution that can scale to 10,000+ records with full audit trail, security enforcement, and modern UX!
