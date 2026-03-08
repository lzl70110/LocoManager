# Entities Overview

This document lists all domain entities used in LocoManager.

## Common base
### AuditEntity
- Id
- CreatedOn
- CreatedBy
- ModifiedOn
- ModifiedBy
- IsDeleted
- DateDeleted
- DeletedBy

### ValuesEntity
- StartValue
- EndValue
- Amount

### RepairBase
- BeginRepair
- EndRepair
- Note

---

## Domain entities

### Locomotive
- Number
- Type
- MeasuringUnit
- FuelCapacity
- AxleCount
- TotalEngineHours
- TotalWorkingDays
- LastPlannedRepairType
- LastPlannedRepairDate
- LastAxleMeasurementDate
- InterAxleMeasurementPeriodDays

### Fuel
- LocomotiveId
- ReFuel
- RecordedOn

### ShiftWork
- LocomotiveId
- ShiftDate
- Shift
- EngineHoursUsed
- IsAWorkingDay

### WorkdayCalendar
- Date
- IsWorkingDay
- Description

### PlannedRepair
(Inherits `RepairBase`)
- LocomotiveId
- AcceptanceRecordedOn
- AcceptanceRecordedBy
- AcceptanceUnit
- AcceptanceValue
- AcceptanceFuelAvailable
- PlannedType

### CorrectiveRepair
(Inherits `RepairBase`)
- LocomotiveId
- AcceptanceRecordedOn
- AcceptanceRecordedBy
- AcceptanceUnit
- AcceptanceValue
- AcceptanceFuelAvailable
- Reason

### Reading
- LocomotiveId
- RecordedOn
- RecordedBy
- Unit
- Value
- FuelAvailable

---

## Enums
- LocomotiveType
- MeasuringUnits
- Shift
- ShiftCode
- AuditAction

