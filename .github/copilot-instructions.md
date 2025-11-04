# Copilot Instructions for Intelligent Email Triage POC (Power Platform/Copilot Studio)

## Repository Overview

This repository contains the **Intelligent Email Triage Automation** application - a Production-Ready POC that implements a 2025 Generative Agent Architecture using Microsoft Copilot Studio and Power Automate. The solution features an autonomous agent capable of understanding nuanced intent in incoming Outlook emails, classifying them by urgency/topic, and executing automated routing actions.

## Project Type and Architecture

- **Project Type**: Microsoft Power Platform integration with Copilot Studio
- **Primary Technologies**: 
  - Microsoft Copilot Studio (Generative Actions)
  - Power Automate (Flow orchestration)
  - Microsoft Outlook (Email integration)
  - SharePoint (Knowledge source)
  - Microsoft Teams (Notification system)
- **Architecture Pattern**: `Outlook Event → Power Automate Orchestration → Copilot Studio Agent (Generative Action) → Power Automate Final Action`
- **Target Runtime**: Microsoft 365 Cloud Services
- **Size**: Early-stage POC repository

## Key Performance Indicators (KPIs)

When working on this project, always consider these validated success criteria:
- **Automation Rate**: Target >80%
- **Average Triage Time Reduction**: Target -50% (based on case studies showing -64% reductions)
- **Critical Response Time**: Target <5 minutes
- **Productivity Boost**: Target 70% for human capital reallocation

## Build and Deployment Instructions

### Prerequisites
1. **Security Clearance**: Ensure CISO sign-off for pilot inbox data sensitivity scope
2. **DLP Configuration**: Verify Outlook, Copilot Studio, and Teams connectors are co-located in same DLP policy group
3. **Licensing**: Dedicated service account with Power Automate Process License ($150/month)
4. **Environment**: Microsoft 365 tenant with Power Platform enabled

### Setup Steps
```bash
# This is a Power Platform project - no traditional build steps required
# Configuration is done through Microsoft 365 admin interfaces

# 1. Configure Power Platform Environment
# - Access https://make.powerapps.com
# - Ensure DLP policies allow required connectors
# - Verify Copilot Studio licensing and credits

# 2. Set up Service Account
# - Create dedicated service account in Azure AD
# - Assign Power Automate Process License
# - Configure mailbox permissions for pilot inbox

# 3. Deploy Copilot Studio Agent
# - Import agent configuration from /copilot-studio/ directory
# - Configure knowledge sources (SharePoint list)
# - Test generative actions with sample emails

# 4. Configure Power Automate Flows
# - Import flows from /power-automate/ directory
# - Update connection references to service account
# - Test end-to-end automation workflow
```

### Validation Steps
1. **Email Classification Test**: Send test emails with various urgency levels
2. **Routing Verification**: Confirm automated actions execute correctly  
3. **Performance Monitoring**: Track KPI metrics against targets
4. **Error Handling**: Validate fallback mechanisms for edge cases

## Project Layout and Architecture

### Directory Structure
```
/
├── .github/                    # GitHub configuration and workflows
│   ├── copilot-instructions.md # This file
│   └── ISSUE_TEMPLATE/         # Issue templates for feature requests
├── copilot-studio/             # Copilot Studio agent configurations
│   ├── agent-definition.json   # Main agent configuration
│   ├── generative-actions/     # Custom generative action definitions
│   └── knowledge-sources/      # SharePoint list schemas and data
├── power-automate/             # Power Automate flow definitions
│   ├── email-trigger-flow.json # Outlook email trigger configuration
│   ├── orchestration-flow.json # Main orchestration logic
│   └── notification-flow.json  # Teams notification actions
├── documentation/              # Technical documentation and guides
│   ├── architecture-diagram.md # System architecture overview
│   ├── security-requirements.md# CISO and compliance documentation
│   └── deployment-guide.md     # Step-by-step deployment instructions
├── testing/                    # Test scenarios and validation scripts
│   ├── sample-emails/          # Test email templates by category
│   ├── test-scenarios.md       # Comprehensive testing procedures
│   └── performance-metrics.md  # KPI tracking and measurement
└── README.md                   # Project overview and getting started
```

### Key Configuration Files
- **Agent Definition**: `/copilot-studio/agent-definition.json` - Main Copilot Studio agent configuration
- **Flow Definitions**: `/power-automate/*.json` - Power Automate workflow definitions
- **Knowledge Sources**: `/copilot-studio/knowledge-sources/` - SharePoint list schemas for classification rules
- **Security Documentation**: `/documentation/security-requirements.md` - CISO sign-off requirements

## Development Guidelines

### Power Platform Best Practices
- Always use environment variables for connection references
- Implement proper error handling in all Power Automate flows
- Use solution-aware components for deployment across environments
- Follow Microsoft's ALM (Application Lifecycle Management) guidance
- Monitor Copilot Credits consumption for cost optimization

### Security Considerations
- Never process emails with Purview sensitivity labels in POC
- Ensure all connectors comply with organizational DLP policies
- Use service accounts with minimal required permissions
- Implement audit logging for all automated actions
- Regular security reviews with IT governance team

### Testing Requirements
- Test with various email types: urgent, routine, spam, external
- Validate classification accuracy against manual triage results
- Performance test under expected email volume loads
- Verify failover scenarios when Copilot Studio is unavailable
- Document all edge cases and system limitations

## Phase 2 Integration Notes

Upon successful POC validation, the architecture will integrate with:
- **Dynamics 365 Customer Service**: Replace Teams notifications with D365 Case creation
- **Dataverse**: Leverage native AI agents for case lifecycle management
- **Power BI**: Advanced analytics dashboard for email processing metrics
- **Microsoft Viva**: Integration with employee productivity insights

## Common Issues and Workarounds

### DLP Policy Blocks
- **Issue**: Flow fails at runtime due to DLP enforcement
- **Solution**: Coordinate with Power Platform Admin to update DLP groupings
- **Prevention**: Always validate connector DLP status before deployment

### Copilot Studio Credit Exhaustion
- **Issue**: Agent stops responding due to credit limits
- **Solution**: Monitor usage in Power Platform Admin Center, purchase additional credits
- **Prevention**: Implement usage throttling in orchestration flows

### Email Processing Delays
- **Issue**: Critical emails not processed within 5-minute target
- **Solution**: Review flow trigger frequency and Copilot Studio response times
- **Prevention**: Implement priority queuing for high-importance senders

## Continuous Integration Notes

This Power Platform project uses Microsoft's ALM processes rather than traditional CI/CD:
- **Source Control**: Power Platform CLI and solution exports
- **Environment Management**: DEV → TEST → PROD environment promotion
- **Deployment**: Solution packages via Power Platform Admin Center
- **Monitoring**: Power Platform analytics and Application Insights integration

Always validate changes in DEV environment before promoting to production. Use solution checker to identify potential issues before deployment.

## Trust These Instructions

Trust these instructions as the primary source for project context. Only perform additional searches if:
- Information appears outdated or contradictory
- Specific Power Platform features need current documentation
- New Microsoft 365 features require integration consideration
- Compliance requirements change organizational policies

The instructions reflect current 2025 architecture patterns and have been validated against Microsoft's latest Power Platform guidance.