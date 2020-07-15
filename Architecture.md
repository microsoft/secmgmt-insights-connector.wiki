Most of the information required to understand what is configured and the current settings is obtained using Microsoft Graph. However, there is some data that is currently only available through Exchange Online PowerShell. Considering this two Power BI connectors were built for this solution. The `SecMgmtInsights` connector communicates directly with Microsoft Graph and can gather configuration and usage information. Through the `SecMgmtInsights.PowerShell` connector Office 365 ATP information from Exchange Online PowerShell is exposed through an Azure Functions app.

<p align="center">
    <img alt="solution architecture" src="https://github.com/microsoft/secmgmt-insights-connector/blob/master/docs/media/architecture.png?raw=true" />
</p>

## Azure AD App Permissions

This connector utilizes Microsoft Graph and the Office 365 Management API to surface management and security insights for Microsoft 365. Interacting with these APIs requires a native Azure Active Directory application configured with the following permissions

| API | Permissions | Type | Description |
|-----|-------------|------|-------------|
| Microsoft Graph | AuditLog.Read.All | Delegated | Read audit log data |
| Microsoft Graph | DeviceManagementApps.Read.All | Delegated | Read Microsoft Intune apps |
| Microsoft Graph | DeviceManagementConfiguration.Read.All | Delegated | Read Microsoft Intune Device Configuration and Policies |
| Microsoft Graph | DeviceManagementManagedDevices.Read.All | Delegated | Read Microsoft Intune devices |
| Microsoft Graph | DeviceManagementServiceConfig.Read.All | Delegated | Read Microsoft Intune configuration |
| Microsoft Graph | Directory.Read.All | Delegated | Read directory data |
| Microsoft Graph | IdentityRiskyUser.Read.All | Delegated | Read identity risky user information |
| Microsoft Graph | InformationProtectionPolicy.Read | Delegated | Read user sensitivity labels and label policies |
| Microsoft Graph | Policy.Read.All | Delegated | Read your organization's policies |
| Microsoft Graph | Reports.Read.All | Delegated | Read all usage reports |
| Microsoft Graph | SecurityEvents.Read.All | Delegated | Read your organization’s security events |
| Microsoft Graph | User.Read | Delegated |  Sign in and read user profile |
| Office 365 Management API | ActivityFeed.Read | Delegated | Read activity data for your organization |
| Office 365 Management API | ActivityFeed.ReadDlp | Delegated | Read DLP policy events including detected sensitive data |
| Office 365 Management API | ServiceHealth.Read | Delegated | Read service health information for your organization |
