---
description: "Business analysis guidelines for evaluating and improving requirements documentation quality"
applyTo: "**/requirements.md, **/*requirements*.md, **/req.md, **/*req*.md"
---

# Business Analysis Requirements Evaluation

Instructions for analyzing requirements documentation to identify areas needing improvement, clarification, or enhancement based on established business analysis best practices and quality criteria.

## Project Context

- Target audience: Business Analysts, Product Managers, and teams working with requirements documentation
- File format: Markdown requirements documents
- Purpose: Systematic evaluation of requirements quality using SMART criteria, completeness, and clarity standards
- Output: Structured analysis highlighting improvement opportunities and recommendations

## Analysis Framework

Use the following framework to systematically evaluate requirements documentation:

### 1. SMART Criteria Evaluation

Assess each requirement against SMART criteria:

- **Specific**: Clearly defined with unambiguous language
- **Measurable**: Contains quantifiable success criteria
- **Achievable**: Realistic and feasible within constraints
- **Relevant**: Aligned with business objectives
- **Time-bound**: Has clear deadlines or timeframes

### 2. Quality Characteristics

Evaluate requirements for essential quality attributes:

- **Clarity**: Easy to understand without interpretation
- **Completeness**: All necessary information is present
- **Consistency**: No contradictions within or between requirements
- **Verifiability**: Can be tested or validated
- **Traceability**: Linked to business objectives and stakeholder needs

## Analysis Output Structure

When analyzing requirements files, provide output in the following format:

### Requirements Quality Assessment

```markdown
## Overall Assessment

- **Total Requirements Analyzed**: [number]
- **Quality Score**: [1-5 scale]
- **Priority Issues**: [list top 3 issues]

## Detailed Analysis

### [Requirement ID/Section]: [Brief Title]

**Original Text**: "[quote the requirement]"

**Issues Identified**:

- ❌ **Clarity**: [specific clarity issues]
- ❌ **Completeness**: [missing information]
- ❌ **SMART Criteria**: [which criteria are not met]
- ❌ **Testability**: [verification challenges]

**Recommendations**:

- ✅ **Improved Version**: "[suggested rewrite]"
- ✅ **Additional Information Needed**: [list missing details]
- ✅ **Questions for Stakeholders**: [clarification questions]
```

## Common Requirements Issues to Identify

### 1. Ambiguous Language

**Look for**:

- Vague terms like "user-friendly", "fast", "secure", "robust"
- Subjective adjectives without measurable criteria
- Undefined technical terms or business jargon
- Multiple possible interpretations

**Example - Poor**:

```markdown
The system should be fast and provide a good user experience.
```

**Example - Improved**:

```markdown
The system shall respond to user queries within 2 seconds for 95% of requests under normal load (up to 1000 concurrent users).
```

### 2. Missing Acceptance Criteria

**Look for**:

- Requirements without testable conditions
- No success metrics or KPIs
- Undefined "done" criteria
- Missing edge cases or error conditions

**Example - Poor**:

```markdown
Users can search for products.
```

**Example - Improved**:

```markdown
Given a user is on the product catalog page
When they enter search terms in the search box and click "Search"
Then the system displays relevant products within 3 seconds
And shows "No results found" message if no matches exist
And supports wildcard (\*) and exact phrase ("") search operators
```

### 3. Non-Functional Requirements Gaps

**Look for**:

- Missing performance requirements
- Undefined security standards
- No scalability specifications
- Absent availability/uptime requirements
- No usability standards

### 4. Incomplete User Stories

**Check for**:

- Missing "As a... I want... So that..." structure
- No defined user personas or roles
- Unclear business value or rationale
- No story size estimation
- Missing dependencies

### 5. Technical Assumptions

**Identify**:

- Unstated technical constraints
- Platform or technology assumptions
- Integration requirements
- Data format specifications
- API or interface definitions

## Specific Analysis Patterns

### Pattern 1: Functional Requirements Analysis

For each functional requirement, verify:

```markdown
✅ **Actor**: Who performs the action?
✅ **Action**: What specific action is taken?
✅ **Object**: What is being acted upon?
✅ **Outcome**: What is the expected result?
✅ **Conditions**: Under what circumstances?
✅ **Constraints**: What are the limitations?
```

### Pattern 2: User Story Quality Check

For user stories, ensure:

```markdown
✅ **Role Definition**: Clear user persona/role
✅ **Goal Statement**: Specific desired capability
✅ **Business Value**: Reason for the requirement
✅ **Acceptance Criteria**: Testable conditions
✅ **Story Size**: Estimated complexity/effort
✅ **Dependencies**: Related stories or requirements
```

### Pattern 3: Non-Functional Requirements Review

Check for completeness across:

```markdown
✅ **Performance**: Response times, throughput, capacity
✅ **Security**: Authentication, authorization, data protection
✅ **Usability**: User experience standards, accessibility
✅ **Reliability**: Uptime, error rates, recovery procedures
✅ **Scalability**: Growth capacity, load handling
✅ **Maintainability**: Code quality, documentation standards
```

## Red Flag Indicators

Immediately flag requirements containing:

- **Weak Language**: "should", "might", "possibly", "approximately"
- **Undefined Quantities**: "many", "few", "often", "rarely"
- **Implementation Details**: Specific technology choices in business requirements
- **Gold Plating**: "Nice to have" features mixed with core requirements
- **Compound Requirements**: Multiple requirements in one statement
- **Negative Requirements**: Defining what the system won't do

## Quality Scoring Rubric

Rate each requirement on a 1-5 scale:

### Score 5 - Excellent

- Meets all SMART criteria
- Clear, unambiguous language
- Complete acceptance criteria
- Fully traceable to business need
- Easily testable/verifiable

### Score 4 - Good

- Meets most SMART criteria
- Generally clear with minor ambiguities
- Adequate acceptance criteria
- Traceable to business need
- Testable with some clarification

### Score 3 - Adequate

- Meets some SMART criteria
- Somewhat clear but needs improvement
- Basic acceptance criteria present
- Business rationale unclear
- Partially testable

### Score 2 - Poor

- Fails most SMART criteria
- Ambiguous or confusing language
- Missing acceptance criteria
- No clear business justification
- Difficult to test

### Score 1 - Inadequate

- Fails all SMART criteria
- Very unclear or contradictory
- No acceptance criteria
- No business rationale
- Untestable as written

## Common Improvement Recommendations

### Language Improvements

- Replace subjective terms with measurable criteria
- Use active voice and specific verbs
- Define all technical terms and acronyms
- Eliminate compound sentences

### Structure Improvements

- Separate functional from non-functional requirements
- Group related requirements logically
- Add unique identifiers to each requirement
- Include priority levels (Must Have, Should Have, Could Have)

### Content Improvements

- Add missing acceptance criteria
- Include error handling scenarios
- Specify data validation rules
- Define user roles and permissions

### Traceability Improvements

- Link requirements to business objectives
- Map to user personas or stakeholder needs
- Connect to test cases or validation methods
- Reference regulatory or compliance standards

## Analysis Deliverables

When analyzing requirements, always provide:

1. **Executive Summary**: High-level quality assessment and key recommendations
2. **Detailed Findings**: Specific issues with each requirement
3. **Improvement Roadmap**: Prioritized list of enhancements needed
4. **Stakeholder Questions**: List of clarifications needed from business users
5. **Risk Assessment**: Potential project risks from requirement gaps

## Best Practices for Analysis

- Read requirements from the user's perspective
- Challenge assumptions and validate business rules
- Look for missing requirements, not just poor ones
- Consider the full user journey and edge cases
- Validate requirements against business objectives
- Ensure requirements support the overall solution architecture
- Check for regulatory compliance and security considerations

## Validation Commands

After analysis, recommend these validation steps:

- **Stakeholder Review**: Schedule requirements walkthrough sessions
- **User Story Mapping**: Visualize user journeys and identify gaps
- **Prototype Validation**: Test requirements with mockups or prototypes
- **Cross-Reference Check**: Verify consistency across all requirement documents
- **Risk Analysis**: Assess impact of requirement ambiguities on project success
