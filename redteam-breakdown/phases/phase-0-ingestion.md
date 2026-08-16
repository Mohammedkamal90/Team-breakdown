## Phase 0: INGESTION

### Objective
Read and parse **Protocol-Breakdown** output (`breakdown.md`) to build initial hypothesis list from deep semantic analysis.

### Inputs Required
- `breakdown.md` — Protocol-Breakdown skill output (structured markdown with Phases 0-6 analysis)

### Steps

#### Step 0.1: Validate Breakdown Output

```javascript
function validateBreakdownOutput(breakdownPath) {
    const requiredSections = [
        'TL;DR',           // Phase 1 summary box
        'PHASE 1',         // Protocol Summary
        'PHASE 2',         // Core Components Deep Dive
        'PHASE 3',         // User Interactions & Edge Cases
        'PHASE 4',         // Money Flows
        'PHASE 5',         // Invariants & Assumptions
        'PHASE 6'          // Attack Surface & Battle Plan
    ];
    
    if (!existsSync(breakdownPath)) {
        throw new Error(`Missing breakdown.md at ${breakdownPath}`);
    }
    
    const content = readFileSync(breakdownPath, 'utf-8');
    
    for (const section of requiredSections) {
        if (!content.includes(section)) {
            console.warn(`⚠️ Missing section: ${section} — partial breakdown`);
        }
    }
    
    if (!content.includes('PROTOCOL:') && !content.includes('Protocol:')) {
        throw new Error('Invalid breakdown.md: missing TL;DR protocol header');
    }
    
    return content;
}
```

#### Step 0.2: Extract Protocol Context from Breakdown

Parse Breakdown's prose analysis into structured context object:

```javascript
function extractProtocolContextFromBreakdown(breakdownContent) {
    const context = {
        // === From TL;DR Box (Phase 1 header) ===
        protocolType: extractTlDrField(breakdownContent, 'TYPE') || 'unknown',
        protocolName: extractTlDrField(breakdownContent, 'PROTOCOL'),
        complexity: extractTlDrField(breakdownContent, 'COMPLEXITY') || 'Medium',
        coreContractsCount: extractCount(breakdownContent, 'CORE CONTRACTS'),
        
        // === From Phase 1: System Architecture ===
        contracts: extractContracts(breakdownContent),
        components: extractComponents(breakdownContent),
        entryPoints: extractEntryPoints(breakdownContent),
        externalDependencies: extractExternalDeps(breakdownContent),
        
        // === From Phase 2: Core Components Deep Dive ===
        stateVariables: extractStateVariables(breakdownContent),
        valueBearingVariables: extractValueBearingVars(breakdownContent),
        keyFunctions: extractKeyFunctions(breakdownContent),
        
        // === From Phase 3: User Interactions & Edge Cases ===
        userFlows: extractUserFlows(breakdownContent),
        edgeCases: extractEdgeCases(breakdownContent),
        privilegedRoles: extractPrivilegedRoles(breakdownContent),
        
        // === From Phase 4: Money Flows (CRITICAL for exploits) ===
        moneyFlows: extractMoneyFlows(breakdownContent),
        assetsAtRisk: extractAssetsAtRisk(breakdownContent),
        feeStructure: extractFeeStructure(breakdownContent),
        accountingModel: extractAccountingModel(breakdownContent),
        
        // === From Phase 5: Invariants & Trust Assumptions ===
        invariants: extractInvariants(breakdownContent),
        trustAssumptions: extractTrustAssumptions(breakdownContent),
        
        // === From Phase 6: Attack Surface & Battle Plan ===
        highRiskAreas: extractHighRiskAreas(breakdownContent),
        weaknessPatterns: extractWeaknessPatterns(breakdownContent),
        auditorBattlePlan: extractBattlePlan(breakdownContent)
    };
    
    return context;
}

// ====== Extraction Helpers ======

// These functions parse Breakdown's structured markdown into data
// They use regex/section parsing to extract structured info from prose

function extractTlDrField(content, fieldName) {
    const regex = new RegExp(`${fieldName}:\\s*([^\n]+)`);
    const match = content.match(regex);
    return match ? match[1].trim() : null;
}

function extractContracts(content) {
    // Parse Phase 1.2 System Architecture section for contract list
    const contracts = [];
    const contractRegex = /(?:`?)(\w+\.sol)(?:`?)[:\s]+([^\n]+)/g;
    let match;
    while ((match = contractRegex.exec(content)) !== null) {
        contracts.push({
            name: match[1],
            purpose: match[2].trim(),
            location: extractLocation(content, match[1])
        });
    }
    return contracts;
}

function extractEntryPoints(content) {
    // Parse Phase 3.1 Regular User Entrypoints
    const entries = [];
    const funcRegex /(?:^|\n)\s*[-*]\s+`(?:\w+\.)?(\w+)\([^)]*\)`/gm;
    let match;
    while ((match = funcRegex.exec(content)) !== null) {
        entries.push({
            name: match[1],
            access: determineAccess(content, match[1]),
            criticality: assessCriticality(content, match[1])
        });
    }
    return entries;
}

function extractMoneyFlows(content) {
    // Parse Phase 4 Money Flows section (CRITICAL for exploit targeting)
    const flows = [];
    const flowHeaders = ['Inflows', 'Internal Movements', 'Outflows', 'Fee Structure'];
    
    for (const header of flowHeaders) {
        const sectionStart = content.indexOf(header);
        if (sectionStart === -1) continue;
        
        const sectionEnd = content.indexOf('\n##', sectionStart + 1);
        const section = content.slice(sectionStart, sectionEnd > -1 ? sectionEnd : content.length);
        
        flows.push({
            type: header.toLowerCase().replace(' ', '_'),
            details: parseFlowDetails(section)
        });
    }
    
    return flows;
}

function extractAssetsAtRisk(content) {
    // Find value-bearing state variables from Phase 2 + Phase 4
    const assets = [];
    
    // Look for balance mappings, token holdings, share variables
    const assetPatterns = [
        /mapping\s*\(\w+\s*=>\s*\w*\)\s*(private\s+)?(balance|balances)/gi,
        /mapping\s*\(\w+\s*=>\s*(uint256|address)\)\s*(private\s+)?(shares|totalSupply)/gi,
        /(IERC20|address)\s+(public\s+)?(token|asset|underlying)/gi
    ];
    
    for (const pattern of assetPatterns) {
        let match;
        while ((match = pattern.exec(content)) !== null) {
            assets.push({
                variable: match[0],
                type: inferAssetType(match[0]),
                location: findVarLocation(content, match[0]),
                estimatedValue: 'unknown' // Would need runtime data
            });
        }
    }
    
    return assets;
}

function extractTrustAssumptions(content) {
    // Parse Phase 5 Invariants & Assumptions section
    const assumptions = [];
    const sectionStart = content.indexOf('PHASE 5');
    const sectionEnd = content.indexOf('PHASE 6');
    
    if (sectionStart === -1) return assumptions;
    
    const phase5Content = content.slice(sectionStart, sectionEnd > -1 ? sectionEnd : content.length);
    
    // Find assumption statements
    const assumptionPatterns = [
        /assumes?\s+[^\n]+/gi,
        /trusts?\s+[^\n]+/gi,
        /requires?\s+[^\n]+\s+to be\s+[^\n]+/gi
    ];
    
    for (const pattern of assumptionPatterns) {
        let match;
        while ((match = pattern.exec(phase5Content)) !== null) {
            const assumptionText = match[0].trim();
            
            // Classify as breakable by external attacker or not
            const isBreakable = !isOperationalAssumption(assumptionText);
            
            assumptions.push({
                id: `TA_${assumptions.length + 1}`,
                text: assumptionText,
                category: categorizeAssumption(assumptionText),
                breakableByExternalAttacker: isBreakable,
                affectedComponent: findAffectedComponent(content, assumptionText),
                sourceSection: 'Phase 5'
            });
        }
    }
    
    return assumptions;
}

function extractHighRiskAreas(content) {
    // Parse Phase 6.1 High-Risk Areas
    const areas = [];
    const sectionStart = content.indexOf('6.1') || content.indexOf('High-Risk Areas');
    
    if (sectionStart === -1) return areas;
    
    // Extract specific high-risk code references
    const riskPattern = /(?:^|\n)\s*(?:[-*]|\d+\.)\s*[**]?([^\*:*]+)[**]?:\s*([^\n]+)/g;
    let match;
    
    while ((match = riskPattern.exec(content.slice(sectionStart))) !== null) {
        if (match.index > 2000) break; // Stay within Phase 6
        
        areas.push({
            id: `HRA_${areas.length + 1}`,
            title: match[1].trim(),
            description: match[2].trim(),
            location: extractCodeRef(match[0]),
            severity: assessSeverity(match[0]),
            sourceSection: 'Phase 6.1'
        });
    }
    
    return areas;
}

function extractWeaknessPatterns(content) {
    // Parse Phase 6.2 Protocol-Specific Weakness Patterns
    const patterns = [];
    
    // Look for concrete weakness descriptions with code refs
    const weaknessPattern = /(?:share price|inflation|dead share|zero.*supply|rounding|first depositor|reentrancy|flash loan|oracle|manipulation)[^\n]*/gi;
    let match;
    
    while ((match = weaknessPattern.exec(content)) !== null) {
        // Only include if in Phase 6 area
        if (content.lastIndexOf('PHASE 6', match.index) > content.lastIndexOf('PHASE 5', match.index)) {
            patterns.push({
                id: `WP_${patterns.length + 1}`,
                pattern: match[0].trim(),
                location: extractCodeRef(match[0]),
                category: categorizeWeakness(match[0]),
                sourceSection: 'Phase 6.2'
            });
        }
    }
    
    return patterns;
}

function extractBattlePlan(content) {
    // Parse Phase 6.5 Auditor Battle Plan
    const plan = [];
    const sectionStart = content.indexOf('6.5') || content.indexOf('Battle Plan');
    
    if (sectionStart === -1) return plan;
    
    // Extract ordered investigation steps
    const stepPattern = /\d+\.\s+\*\*[^*]+\*\*[^\n]*/g;
    let match;
    
    while ((match = stepPattern.exec(content.slice(sectionStart))) !== null) {
        if (match.index > 3000) break;
        
        plan.push({
            step: plan.length + 1,
            instruction: match[0].trim(),
            priority: assessPriority(match[0]),
            targetContract: extractTargetContract(match[0])
        });
    }
    
    return plan;
}
```

#### Step 0.3: Generate Hypotheses from Breakdown Intelligence

**KEY ARCHITECTURAL CHANGE**: Hypotheses now come from Breakdown's **semantic understanding**, not Trackator's template-based alerts.

```javascript
function generateHypothesesFromBreakdown(context) {
    const hypotheses = [];
    
    // ====== SOURCE 1: High-Risk Areas (Phase 6.1) ======
    console.log('\n📋 Generating hypotheses from High-Risk Areas...');
    for (const area of context.highRiskAreas) {
        hypotheses.push({
            id: `HYP_HRA_${area.id}`,
            source: 'breakdown_high_risk_area',
            sourceSection: area.sourceSection,
            target: area.location || `${area.title}`,
            title: `High Risk: ${area.title}`,
            description: area.description,
            priorityScore: calculateAreaPriority(area),
            severity: area.severity,
            status: 'PENDING',
            phase: 0,
            evidence: [],
            executionTrace: null,
            forkResult: null,
            createdAt: Date.now()
        });
    }
    
    // ====== SOURCE 2: Weakness Patterns (Phase 6.2) ======
    console.log('\n📋 Generating hypotheses from Weakness Patterns...');
    for (const pattern of context.weaknessPatterns) {
        hypotheses.push({
            id: `HYP_WP_${pattern.id}`,
            source: 'breakdown_weakness_pattern',
            sourceSection: pattern.sourceSection,
            target: pattern.location || pattern.pattern.slice(0, 50),
            title: `Weakness Pattern: ${pattern.category}`,
            description: pattern.pattern,
            priorityScore: calculatePatternPriority(pattern),
            severity: assessWeaknessSeverity(pattern),
            status: 'PENDING',
            phase: 0,
            evidence: [],
            executionTrace: null,
            forkResult: null,
            createdAt: Date.now()
        });
    }
    
    // ====== SOURCE 3: Breakable Trust Assumptions (Phase 5 → 6.3) ======
    console.log('\n📋 Generating hypotheses from Breakable Assumptions...');
    const breakableAssumptions = context.trustAssumptions.filter(a => a.breakableByExternalAttacker);
    
    for (const assumption of breakableAssumptions) {
        hypotheses.push({
            id: `HYP_TA_${assumption.id}`,
            source: 'breakdown_trust_assumption',
            sourceSection: assumption.sourceSection,
            target: assumption.affectedComponent || 'protocol',
            title: `Breakable Assumption: ${assumption.category}`,
            description: assumption.text,
            priorityScore: calculateAssumptionPriority(assumption),
            severity: assumptionConfidenceToSeverity(assumption),
            status: 'PENDING',
            phase: 0,
            evidence: [],
            executionTrace: null,
            forkResult: null,
            createdAt: Date.now()
        });
    }
    
    // ====== SOURCE 4: Money Flow Targets (Phase 4) ======
    console.log('\n📋 Generating hypotheses from Money Flow targets...');
    for (const asset of context.assetsAtRisk) {
        // Only create hypothesis if asset has clear exploitation path
        if (hasExploitationPath(asset, context)) {
            hypotheses.push({
                id: `HYP_MF_${context.assetsAtRisk.indexOf(asset) + 1}`,
                source: 'breakdown_money_flow',
                sourceSection: 'Phase 4',
                target: `${asset.variable} (${asset.type})`,
                title: `Value Target: ${asset.variable}`,
                description: `Value-bearing variable that could be manipulated for profit extraction`,
                priorityScore: calculateAssetPriority(asset, context),
                severity: 'high',
                status: 'PENDING',
                phase: 0,
                evidence: [],
                executionTrace: null,
                forkResult: null,
                createdAt: Date.now()
            });
        }
    }
    
    // Sort by priority score (descending)
    const sorted = hypotheses.sort((a, b) => b.priorityScore - a.priorityScore);
    
    console.log(`\n✅ Generated ${sorted.length} hypotheses from Breakdown:`);
    console.log(`   - ${sorted.filter(h => h.source.includes('high_risk')).length} from High-Risk Areas`);
    console.log(`   - ${sorted.filter(h => h.source.includes('weakness')).length} from Weakness Patterns`);
    console.log(`   - ${sorted.filter(h => h.source.includes('assumption')).length} from Breakable Assumptions`);
    console.log(`   - ${sorted.filter(h => h.source.includes('money_flow')).length} from Money Flow Targets`);
    
    return sorted;
}

// ====== Priority Scoring Functions ======

function calculateAreaPriority(area) {
    let score = 20; // Base score for being a high-risk area
    
    if (area.severity === 'critical') score += 30;
    else if (area.severity === 'high') score += 20;
    else if (area.severity === 'medium') score += 10;
    
    // Bonus for specific vulnerability types
    if (area.title.toLowerCase().includes('reentrancy')) score += 15;
    if (area.title.toLowerCase().includes('flash loan')) score += 15;
    if (area.title.toLowerCase().includes('access control')) score += 10;
    if (area.title.toLowerCase().includes('oracle')) score += 10;
    if (area.title.toLowerCase().includes('money') || area.title.toLowerCase().contains('fund')) score += 15;
    
    return Math.min(100, score);
}

function calculatePatternPriority(pattern) {
    let score = 15; // Base score for weakness pattern
    
    const highValueKeywords = ['reentrancy', 'flash loan', 'inflation', 'dead share', 'rounding', 'oracle'];
    for (const keyword of highValueKeywords) {
        if (pattern.pattern.toLowerCase().includes(keyword)) {
            score += 12;
        }
    }
    
    return Math.min(100, score);
}

function calculateAssumptionPriority(assumption) {
    let score = 10; // Base score for breakable assumption
    
    // Higher priority for commonly exploited assumption categories
    const highRiskCategories = ['oracle', 'price', 'external', 'timing', 'storage'];
    if (highRiskCategories.includes(assumption.category.toLowerCase())) {
        score += 20;
    }
    
    return Math.min(100, score);
}

function calculateAssetPriority(asset, context) {
    let score = 25; // Base score for value-bearing variable
    
    // Bonus if involved in money flows
    if (context.moneyFlows.some(f => 
        f.details && f.details.some(d => d.includes(asset.variable))
    )) {
        score += 15;
    }
    
    // Bonus for common target types
    if (asset.type.includes('balance') || asset.type.includes('shares')) {
        score += 10;
    }
    
    return Math.min(100, score);
}
```

#### Step 0.4: Build Final Context Object

```javascript
function buildFinalContext(context, hypotheses) {
    return {
        // Metadata
        version: '3.0.0',
        inputSource: 'protocol-breakdown',
        generatedAt: new Date().toISOString(),
        
        // Protocol identity (from TL;DR)
        protocolType: context.protocolType,
        protocolName: context.protocolName,
        complexity: context.complexity,
        
        // Structural (from Phase 1-2)
        contracts: context.contracts,
        components: context.components,
        entryPoints: context.entryPoints,
        stateVariables: context.stateVariables,
        valueBearingVariables: context.valueBearingVariables,
        
        // Behavioral (from Phase 3-4)
        userFlows: context.userFlows,
        edgeCases: context.edgeCases,
        privilegedRoles: context.privilegedRoles,
        moneyFlows: context.moneyFlows,
        assetsAtRisk: context.assetsAtRisk,
        feeStructure: context.feeStructure,
        
        // Security-relevant (from Phase 5-6)
        invariants: context.invariants,
        trustAssumptions: context.trustAssumptions,
        highRiskAreas: context.highRiskAreas,
        weaknessPatterns: context.weaknessPatterns,
        auditorBattlePlan: context.auditorBattlePlan,
        
        // Generated intelligence
        hypothesisCount: hypotheses.length,
        hypothesisSources: {
            highRiskAreas: hypotheses.filter(h => h.source.includes('high_risk')).length,
            weaknessPatterns: hypotheses.filter(h => h.source.includes('weakness')).length,
            trustAssumptions: hypotheses.filter(h => h.source.includes('assumption')).length,
            moneyFlowTargets: hypotheses.filter(h => h.source.includes('money_flow')).length
        }
    };
}
```

### Breakdown-to-Context Field Mapping

| Breakdown Source | Context Field | Phase |
|-----------------|---------------|-------|
| TL;DR Box | `protocolType`, `protocolName`, `complexity` | Header |
| Phase 1.2 Architecture | `contracts`, `components`, `entryPoints` | Phase 1 |
| Phase 2 Deep Dive | `stateVariables`, `valueBearingVariables`, `keyFunctions` | Phase 2 |
| Phase 3 Entrypoints | `userFlows`, `edgeCases`, `privilegedRoles` | Phase 3 |
| Phase 4 Money Flows | `moneyFlows`, `assetsAtRisk`, `feeStructure`, `accountingModel` | Phase 4 |
| Phase 5 Invariants | `invariants`, `trustAssumptions` | Phase 5 |
| Phase 6.1 High-Risk | `highRiskAreas` | Phase 6 |
| Phase 6.2 Weaknesses | `weaknessPatterns` | Phase 6 |
| Phase 6.5 Battle Plan | `auditorBattlePlan` | Phase 6 |

### Phase 0 Output Artifacts

| Artifact | Format | Description |
|----------|--------|-------------|
| `hypotheses-initial.json` | JSON | Priority-ranked hypothesis list from Breakdown intelligence |
| `protocol-context.json` | JSON | Extracted protocol context for downstream use |
| `breakdown-index.json` | JSON | Maps breakdown.md sections to extracted data (for traceability) |

---

**Key Difference from v2.x (Trackator-based)**:
- **v2.x**: Hypotheses from `alertRules[]` (template-based AST alerts)
- **v3.x**: Hypotheses from **semantic understanding** (human-like protocol comprehension)

This produces higher-quality exploit hypotheses because they're grounded in real protocol behavior, not code patterns.
