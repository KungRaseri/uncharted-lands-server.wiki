# BLOCKER 2: Production System Architecture

> **Status**: Design Phase Complete - Ready for Implementation  
> **Date**: November 25, 2025  
> **Estimated Effort**: 4-6 hours total (3.5-5.5 hours remaining)

---

## Executive Summary

**Problem**: Current production system returns ZERO resources without extractors, contradicting GDD specification of 20% passive/base production. Additionally, uses simple linear levelMultiplier (1.2x, 1.4x, etc.) instead of GDD-specified tier-based multipliers (5x, 10x, 16x).

**Solution**: Refactor production to hybrid model:
- **Base Production** (20%): Always active, even without extractors
- **Extractor Multipliers**: Tier-based (Tier 1: 5x, Tier 2: 10x, Tier 3: 16x)
- **Health Modifier**: Already implemented via `getEffectiveness()` - retain

**Impact**: Fundamental change to game economy - settlements produce resources without extractors (survival), but need extractors for growth (5-16x multiplier).

---

## Current Implementation Analysis

### Code Structure
**File**: `server/src/game/resource-calculator.ts` (426 lines)

**Key Functions**:
1. `calculateProduction()` - Main production calculator (lines 130-210)
2. `calculateProductionOverTime()` - Time-based variant (lines 215-260)
3. `getExtractorMultiplier()` - DEPRECATED tier system (lines 85-95)

### Current Formula (Lines 175-185)
```typescript
// WRONG: Returns ZERO if no extractors
if (!extractors || extractors.length === 0) {
  return { food: 0, water: 0, wood: 0, stone: 0, ore: 0 };
}

// WRONG: Linear level multiplier instead of tier-based
const levelMultiplier = 1 + (structureLevel - 1) * 0.2;
// Level 1 = 1.0x, Level 2 = 1.2x, Level 3 = 1.4x, etc.

const extractorProduction =
  BASE_RATE_PER_TICK *
  plotResourceValue *
  quality *
  resourceBiomeEfficiency *
  levelMultiplier *          // WRONG: Should be tierMultiplier (5x/10x/16x)
  effectiveness *             // CORRECT: Health modifier already works
  tickCount *
  worldTemplateMultiplier;
```

### Gap Analysis

| Component | Current | Required | Gap |
|-----------|---------|----------|-----|
| **Passive Production** | ZERO without extractors (line 145) | 20% base always | ❌ Missing entirely |
| **Extractor Multiplier** | Linear: 1.0x, 1.2x, 1.4x... | Tier 1 (L1-3): 5x<br>Tier 2 (L4-6): 10x<br>Tier 3 (L7-10): 16x | ❌ Wrong formula |
| **Health Modifier** | `getEffectiveness(health)` | `health/100` | ✅ Already correct |
| **Biome Efficiency** | `getBiomeEfficiency(biome)` | Per GDD | ✅ Already correct |
| **Plot Quality** | `plot.qualityMultiplier` | Per GDD | ✅ Already correct |

---

## GDD Specification

### Production Formula (from GDD Section 3.1)
```
BASE_PRODUCTION = tileQuality × biomeEfficiency × 0.2

if (hasExtractor) {
  if (extractorLevel <= 3)  tierMultiplier = 5   // Tier 1
  else if (extractorLevel <= 6)  tierMultiplier = 10  // Tier 2
  else  tierMultiplier = 16                      // Tier 3
} else {
  tierMultiplier = 1  // No extractor = just base
}

healthModifier = structureHealth / 100

TOTAL_PRODUCTION = BASE_PRODUCTION × tierMultiplier × healthModifier
```

### Example Calculations

**Scenario 1**: Plot with quality=50, biomeEfficiency=1.0, NO extractor
```
BASE = 50 × 1.0 × 0.2 = 10 units/tick
MULTIPLIER = 1 (no extractor)
HEALTH = 100% (no structure to damage)
TOTAL = 10 × 1 × 1.0 = 10 units/tick
```

**Scenario 2**: Same plot, Tier 1 FARM (Level 2), 100% health
```
BASE = 50 × 1.0 × 0.2 = 10 units/tick
MULTIPLIER = 5 (Tier 1: Level 2 <= 3)
HEALTH = 100/100 = 1.0
TOTAL = 10 × 5 × 1.0 = 50 units/tick
```

**Scenario 3**: Same plot, Tier 2 FARM (Level 5), 70% health (damaged)
```
BASE = 50 × 1.0 × 0.2 = 10 units/tick
MULTIPLIER = 10 (Tier 2: 4 <= Level 5 <= 6)
HEALTH = 70/100 = 0.7
TOTAL = 10 × 10 × 0.7 = 70 units/tick
```

**Scenario 4**: Same plot, Tier 3 FARM (Level 8), 50% health (critical)
```
BASE = 50 × 1.0 × 0.2 = 10 units/tick
MULTIPLIER = 16 (Tier 3: Level 8 > 6)
HEALTH = 50/100 = 0.5
TOTAL = 10 × 16 × 0.5 = 80 units/tick
```

---

## Proposed Architecture

### Design Principles
1. **Separation of Concerns**: Base production separate from extractor logic
2. **Database Queries**: Minimize plot/structure lookups (performance)
3. **Backward Compatibility**: Maintain existing function signatures
4. **Health Integration**: Preserve `getEffectiveness()` for disaster damage
5. **Edge Case Handling**: Multiple extractors, destroyed structures, invalid data

### New Function Structure

```typescript
// NEW: Calculate base production (always active)
function calculateBaseProduction(
  plot: Plot,
  biomeEfficiency: number
): number {
  const quality = plot.qualityMultiplier || 1;
  return quality × biomeEfficiency × 0.2;
}

// NEW: Get extractor tier multiplier
function getExtractorTierMultiplier(level: number): number {
  if (level <= 3) return 5;   // Tier 1
  if (level <= 6) return 10;  // Tier 2
  return 16;                  // Tier 3
}

// REFACTOR: Main production calculation
async function calculateProduction(
  plot: Plot,
  extractors: StructureWithInfo[],
  tickCount: number,
  biomeName: string,
  worldTemplateMultiplier: number = 1.0
): Promise<Resources> {
  const biomeEfficiency = getBiomeEfficiency(biomeName);
  const production: Resources = { food: 0, water: 0, wood: 0, stone: 0, ore: 0 };
  
  // NEW: Calculate base production for EACH resource type
  for (const resourceType of ['food', 'water', 'wood', 'stone', 'ore']) {
    const baseProduction = calculateBaseProduction(
      plot,
      biomeEfficiency[resourceType]
    );
    
    // Default to 1x multiplier (no extractor = base production only)
    let tierMultiplier = 1;
    let healthModifier = 1.0; // 100% health if no structure
    
    // Check if extractor exists for this resource
    const extractor = extractors?.find(
      e => e.category === 'EXTRACTOR' && 
           EXTRACTOR_RESOURCE_MAP[e.extractorType] === resourceType
    );
    
    if (extractor) {
      tierMultiplier = getExtractorTierMultiplier(extractor.level || 1);
      healthModifier = getEffectiveness(extractor.health);
    }
    
    // Final production = base × tier × health × ticks × worldTemplate
    const totalProduction = 
      baseProduction × 
      tierMultiplier × 
      healthModifier × 
      tickCount × 
      worldTemplateMultiplier;
    
    production[resourceType] += totalProduction;
  }
  
  return production;
}
```

### Edge Cases to Handle

1. **Multiple Extractors of Same Type**
   - **Current**: Accumulates production (FARM + FARM = 2x)
   - **Proposed**: Use HIGHEST level extractor only
   - **Reasoning**: Prevents exploitation, matches real-world (one farm per plot)

2. **Destroyed Extractor** (0% health)
   - **Behavior**: Health modifier = 0, production = base only
   - **Formula**: `base × tier × 0 = 0`, then add base = base production

3. **Plot Without Tile Data**
   - **Behavior**: Return zero production, log warning
   - **Formula**: Skip calculation, prevent crashes

4. **Invalid Extractor Type**
   - **Behavior**: Treat as no extractor (base production only)
   - **Formula**: tierMultiplier = 1

5. **Negative/Invalid Health**
   - **Behavior**: Clamp to 0-100% via `getEffectiveness()`
   - **Already Handled**: Existing function handles this

---

## Implementation Plan

### Step 1: Create Helper Functions (30 min)
**File**: `server/src/game/resource-calculator.ts`

**Tasks**:
- ✅ Analysis complete (already done)
- Add `calculateBaseProduction()` function
- Add `getExtractorTierMultiplier()` function
- Add JSDoc documentation with examples

**Code**:
```typescript
/**
 * Calculate base (passive) resource production from a plot
 * This production happens even WITHOUT extractors (20% of max potential)
 * 
 * @param plot - Plot with quality and resource data
 * @param biomeEfficiency - Biome efficiency for specific resource (0.5-2.0)
 * @returns Base production per tick (20% of max)
 * 
 * @example
 * // Plot with 50 quality, grassland food efficiency 1.2
 * calculateBaseProduction(plot, 1.2)
 * // Returns: 50 × 1.2 × 0.2 = 12 units/tick
 */
function calculateBaseProduction(
  plot: Plot,
  biomeEfficiency: number
): number {
  const quality = plot.qualityMultiplier || 1;
  return quality * biomeEfficiency * 0.2;
}

/**
 * Get extractor tier multiplier based on structure level
 * 
 * Tier 1 (Levels 1-3):  5x multiplier  (Basic extractors)
 * Tier 2 (Levels 4-6):  10x multiplier (Advanced extractors)
 * Tier 3 (Levels 7-10): 16x multiplier (Elite extractors)
 * 
 * @param level - Extractor structure level (1-10)
 * @returns Tier multiplier (5, 10, or 16)
 * 
 * @example
 * getExtractorTierMultiplier(1)  // Returns: 5  (Tier 1)
 * getExtractorTierMultiplier(5)  // Returns: 10 (Tier 2)
 * getExtractorTierMultiplier(9)  // Returns: 16 (Tier 3)
 */
function getExtractorTierMultiplier(level: number): number {
  if (level <= 3) return 5;   // Tier 1: Basic
  if (level <= 6) return 10;  // Tier 2: Advanced
  return 16;                  // Tier 3: Elite
}
```

### Step 2: Refactor Main Production Function (1.5 hours)
**File**: `server/src/game/resource-calculator.ts`

**Tasks**:
- Remove ZERO return when no extractors (line ~145)
- Replace `levelMultiplier` logic with `getExtractorTierMultiplier()`
- Add base production calculation per resource type
- Handle multiple extractors (use highest level only)
- Preserve health effectiveness integration
- Update JSDoc with new formula

**Critical Changes**:
```typescript
// BEFORE (lines 143-150)
if (!extractors || extractors.length === 0) {
  return production; // ZERO production
}

// AFTER
// (Remove this check entirely - base production happens regardless)

// BEFORE (lines 175-178)
const levelMultiplier = 1 + (structureLevel - 1) * 0.2;

// AFTER
const tierMultiplier = getExtractorTierMultiplier(structureLevel);
```

**New Loop Structure**:
```typescript
// Process EACH resource type individually
const resourceTypes: (keyof Resources)[] = ['food', 'water', 'wood', 'stone', 'ore'];

for (const resourceType of resourceTypes) {
  // Step 1: Calculate base production (20% - always active)
  const baseProduction = calculateBaseProduction(
    plot,
    biomeEfficiency[resourceType]
  );
  
  // Step 2: Find extractor for this resource (if any)
  const extractor = extractors?.find(
    e => e.category === 'EXTRACTOR' && 
         EXTRACTOR_RESOURCE_MAP[e.extractorType] === resourceType
  );
  
  // Step 3: Get multiplier (1 if no extractor, 5/10/16 if exists)
  let tierMultiplier = 1;
  let healthModifier = 1.0;
  
  if (extractor) {
    tierMultiplier = getExtractorTierMultiplier(extractor.level || 1);
    healthModifier = getEffectiveness(extractor.health);
  }
  
  // Step 4: Calculate final production
  production[resourceType] = 
    baseProduction *
    tierMultiplier *
    healthModifier *
    tickCount *
    worldTemplateMultiplier;
}
```

### Step 3: Update Time-Based Production (30 min)
**File**: `server/src/game/resource-calculator.ts`

**Tasks**:
- Apply same refactor to `calculateProductionOverTime()`
- Ensure consistency with main function
- Update JSDoc

### Step 4: Testing Phase (1.5-2 hours)

**Unit Tests** (30 min):
```bash
npm test tests/unit/game/resource-calculator.test.ts
```

**Test Scenarios**:
1. ✅ Plot with NO extractor → 20% base production
2. ✅ Plot with Tier 1 extractor (L1-3) → 5x multiplier
3. ✅ Plot with Tier 2 extractor (L4-6) → 10x multiplier
4. ✅ Plot with Tier 3 extractor (L7-10) → 16x multiplier
5. ✅ Damaged extractor (50% health) → 50% production
6. ✅ Destroyed extractor (0% health) → base production only
7. ✅ Multiple extractors → highest level wins

**Integration Tests** (1 hour):
```bash
# Run all integration tests
npm test tests/integration/api/

# Expected:
# - settlements.test.ts: 12/12 passing (already fixed)
# - structures.test.ts: Should still pass
# - plots.test.ts: May need updates if production assertions exist
```

**Manual Testing** (30 min):
1. Start game server
2. Create new settlement (should have base production)
3. Build FARM extractor (should get 5x multiplier)
4. Upgrade FARM to Level 4 (should get 10x multiplier)
5. Damage FARM to 50% health (should reduce production)
6. Monitor game loop performance (maintain 60Hz)

### Step 5: Documentation & Cleanup (30 min)
**Files to Update**:
- ✅ Update `resource-calculator.ts` JSDoc comments
- ✅ Update `BLOCKER-2-ARCHITECTURE.md` with final implementation notes
- ✅ Update `GDD-Implementation-Tracker.md` (mark BLOCKER 2 complete)
- ✅ Add inline comments for complex logic
- ✅ Remove deprecated `getExtractorMultiplier()` function (lines 85-95)

---

## Performance Considerations

### Current Performance
- **Game Loop**: 60Hz (16.67ms per tick)
- **Settlements per Tick**: ~100 settlements processed
- **Production Calculations**: 1 per settlement per tick

### Impact Analysis
**BEFORE**: Single loop through extractors
```typescript
for (const extractor of extractors) {
  // Calculate production
}
```

**AFTER**: Loop through resource types, then find extractor
```typescript
for (const resourceType of resourceTypes) {
  const extractor = extractors?.find(...);
  // Calculate production
}
```

**Complexity**:
- BEFORE: O(E) where E = number of extractors
- AFTER: O(R × E) where R = 5 resource types, E = extractors per plot
- Typical: R=5, E=1-3 → 5-15 operations vs 1-3 (3-5x slower)

**Mitigation**:
- Pre-filter extractors by category once
- Cache biome efficiency lookups
- Minimize plot/structure database queries

**Acceptable Trade-off**: Slight performance hit (still well under 16.67ms budget) for correct game mechanics

---

## Rollback Plan

**If BLOCKER 2 fails**:
1. **Git Revert**: `git revert <commit-hash>`
2. **Database**: No schema changes, safe to revert code
3. **Tests**: Keep test changes, update expectations back to current behavior
4. **Documentation**: Mark BLOCKER 2 as "Attempted - Reverted" in tracker

**Revert Indicators**:
- Integration tests drop below 158/162 passing
- Game loop performance drops below 50Hz
- Production calculations cause crashes
- Economy balance breaks catastrophically

**Safe Rollback Window**: 24 hours after deployment (before players adjust strategies)

---

## Success Criteria

### Functional Requirements
- ✅ Base production (20%) works without extractors
- ✅ Tier 1 (L1-3) gives 5x multiplier
- ✅ Tier 2 (L4-6) gives 10x multiplier
- ✅ Tier 3 (L7-10) gives 16x multiplier
- ✅ Structure health reduces production proportionally
- ✅ Multiple extractors handled correctly (highest level)

### Technical Requirements
- ✅ All unit tests passing
- ✅ Integration tests: 160/162 minimum (maintain current)
- ✅ Game loop: 60Hz maintained (no performance regression)
- ✅ No crashes or errors in production calculations
- ✅ Code coverage: ≥80% for modified functions

### Documentation Requirements
- ✅ JSDoc comments updated with examples
- ✅ Architecture document complete
- ✅ Implementation tracker updated
- ✅ Inline comments for complex logic

---

## Timeline

**Estimated Total**: 4-6 hours

| Step | Task | Est. Time | Status |
|------|------|-----------|--------|
| 1 | Analysis | 30 min | ✅ COMPLETE |
| 2 | Architecture Design | 1 hour | ✅ COMPLETE |
| 3 | Helper Functions | 30 min | 📋 Next |
| 4 | Refactor Main Function | 1.5 hours | 📋 Pending |
| 5 | Update Time-Based Function | 30 min | 📋 Pending |
| 6 | Unit Testing | 30 min | 📋 Pending |
| 7 | Integration Testing | 1 hour | 📋 Pending |
| 8 | Manual Testing | 30 min | 📋 Pending |
| 9 | Documentation & Cleanup | 30 min | 📋 Pending |

**Current Progress**: 1.5 hours complete, 3.5-5.5 hours remaining

---

## Next Action

**PROCEED TO STEP 3**: Implement helper functions

**File to Edit**: `server/src/game/resource-calculator.ts`

**Changes**:
1. Add `calculateBaseProduction()` after line 50
2. Add `getExtractorTierMultiplier()` after `calculateBaseProduction()`
3. Add comprehensive JSDoc comments with examples
4. Run linter to verify code quality

**Command**:
```bash
# After implementing helper functions
npm run lint server/src/game/resource-calculator.ts
```

---

**Document Status**: ✅ COMPLETE - Ready for Implementation  
**Last Updated**: November 25, 2025  
**Next Review**: After Step 6 (Unit Testing)
