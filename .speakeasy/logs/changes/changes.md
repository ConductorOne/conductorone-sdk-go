## Go SDK Changes:
* `ConductoroneApi.Automation.UpdateAutomation()`: 
  *  `request.Request.UpdateAutomationRequest.Automation.CreatedAt` **Removed** (Breaking ⚠️)
  * `response.Automation` **Changed**
    - `DeletedAt` **Added**
    - `UpdatedAt` **Added**
* `ConductoroneApi.VirtualMcpServer.Create()`: 
  *  `request.Request.SkipAutomaticAccess` **Removed** (Breaking ⚠️)
  * `response.VirtualMcpServer` **Changed** (Breaking ⚠️)
    - `AccessProfileId` **Added**
    - `SkipAutomaticAccess` **Removed** (Breaking ⚠️)
    - `UseEntitlementId` **Removed** (Breaking ⚠️)
* `ConductoroneApi.VirtualMcpServer.Get()`: `response.VirtualMcpServer` **Changed** (Breaking ⚠️)
    - `AccessProfileId` **Added**
    - `SkipAutomaticAccess` **Removed** (Breaking ⚠️)
    - `UseEntitlementId` **Removed** (Breaking ⚠️)
* `ConductoroneApi.VirtualMcpServer.List()`: `response.List[]` **Changed** (Breaking ⚠️)
    - `AccessProfileId` **Added**
    - `SkipAutomaticAccess` **Removed** (Breaking ⚠️)
    - `UseEntitlementId` **Removed** (Breaking ⚠️)
* `ConductoroneApi.VirtualMcpServer.Update()`: 
  * `request.Request.VirtualMcpServerServiceUpdateRequest.VirtualMcpServer` **Changed** (Breaking ⚠️)
    - `AccessProfileId` **Added**
    - `SkipAutomaticAccess` **Removed** (Breaking ⚠️)
    - `UseEntitlementId` **Removed** (Breaking ⚠️)
  * `response.VirtualMcpServer` **Changed** (Breaking ⚠️)
    - `AccessProfileId` **Added**
    - `SkipAutomaticAccess` **Removed** (Breaking ⚠️)
    - `UseEntitlementId` **Removed** (Breaking ⚠️)
* `ConductoroneApi.Edge.ListInferenceTopAgents()`: 
  * `request.Request.Dimension` **Changed**
    - `Enum(tbUsageAttributionDimensionEdge)` **Added**
* `ConductoroneApi.LocalMcpGovernance.ReportToolCallResult()`: **Added**
* `ConductoroneApi.ClaudeMcpHook.Handle()`: **Added**
* `ConductoroneApi.Edge.ListUnattributedInferenceTrafficEvents()`: `response.Events[]` **Changed**
    - `OutcomeClass` **Added**
    - `RequestDiagnostics` **Added**
* `ConductoroneApi.AppUserMergeRules.ListSources()`: **Added**
* `ConductoroneApi.Edge.ExportInferenceUsageRollup()`: **Added**
* `ConductoroneApi.Edge.GetInferenceHealth()`: **Added**
* `ConductoroneApi.Edge.GetMyInferenceUsage()`: **Added**
* `ConductoroneApi.Edge.ListInferenceBillingUsage()`: **Added**
* `ConductoroneApi.Edge.ListInferencePricingHistory()`: **Added**
* `ConductoroneApi.Edge.RefreshInferenceModelDiscovery()`: **Added**
* `ConductoroneApi.Edge.RefreshInferencePricing()`: **Added**
* `ConductoroneApi.Edge.ResetInferenceModelPricing()`: **Added**
* `ConductoroneApi.AutomationExecutionActions.RetryAutomationExecutions()`: **Added**
* `ConductoroneApi.FindingRoutingRule.ReorderFindingRoutingRules()`: **Added**
* `ConductoroneApi.FindingTransformationRule.ReorderFindingTransformationRules()`: **Added**
* `ConductoroneApi.CustomRoleRegistry.GetJsonSchema()`: **Added**
* `ConductoroneApi.CustomRoleRegistry.ListActions()`: **Added**
* `ConductoroneApi.CustomRoleRegistry.ListConditions()`: **Added**
* `ConductoroneApi.Edge.PreviewEgressHostDecision()`: 
  *  `request.Request.EdgeServicePreviewEgressHostDecisionRequest.DraftRules.Rules[].ResponseInspectionProfile` **Added**
  *  `response.ResultingRules.Rules[].ResponseInspectionProfile` **Added**
* `ConductoroneApi.CustomRole.Analyze()`: **Added**
* `ConductoroneApi.CustomRole.Create()`: **Added**
* `ConductoroneApi.CustomRole.Delete()`: **Added**
* `ConductoroneApi.CustomRole.Get()`: **Added**
* `ConductoroneApi.CustomRole.GetImpactPreview()`: **Added**
* `ConductoroneApi.CustomRole.List()`: **Added**
* `ConductoroneApi.CustomRole.ListApprovals()`: **Added**
* `ConductoroneApi.CustomRole.ListVersions()`: **Added**
* `ConductoroneApi.CustomRole.PreviewImpact()`: **Added**
* `ConductoroneApi.CustomRole.Retire()`: **Added**
* `ConductoroneApi.CustomRole.Simulate()`: **Added**
* `ConductoroneApi.CustomRole.Update()`: **Added**
* `ConductoroneApi.CustomRole.Validate()`: **Added**
* `ConductoroneApi.CustomRolePublish.Publish()`: **Added**
* `ConductoroneApi.LocalDirectoryMember.Disable()`: **Added**
* `ConductoroneApi.LocalDirectoryMember.Enable()`: **Added**
* `ConductoroneApi.LocalDirectoryMember.Get()`: **Added**
* `ConductoroneApi.LocalDirectoryMember.ResetSignIn()`: **Added**
* `ConductoroneApi.LocalDirectoryMember.Search()`: **Added**
* `ConductoroneApi.MyCredentials.Delete()`: **Added**
* `ConductoroneApi.MyCredentials.FinishEnrollment()`: **Added**
* `ConductoroneApi.MyCredentials.List()`: **Added**
* `ConductoroneApi.MyCredentials.StartEnrollment()`: **Added**
* `ConductoroneApi.MyCredentials.Update()`: **Added**
* `ConductoroneApi.VirtualMcpServer.Search()`: **Added**
* `ConductoroneApi.VirtualMcpServer.Summary()`: **Added**
* `ConductoroneApi.Experience.AddRequestComment()`: **Added**
* `ConductoroneApi.Experience.CompleteProvisioning()`: **Added**
* `ConductoroneApi.Experience.CreateAccessRequest()`: **Added**
* `ConductoroneApi.Experience.DecideApproval()`: **Added**
* `ConductoroneApi.Experience.DiscardReviewDecisions()`: **Added**
* `ConductoroneApi.Experience.GetApproval()`: **Added**
* `ConductoroneApi.Experience.GetCatalogItem()`: **Added**
* `ConductoroneApi.Experience.GetContext()`: **Added**
* `ConductoroneApi.Experience.GetHome()`: **Added**
* `ConductoroneApi.Experience.GetObjectImage()`: **Added**
* `ConductoroneApi.Experience.GetRequest()`: **Added**
* `ConductoroneApi.Experience.GetReview()`: **Added**
* `ConductoroneApi.Experience.ListCatalogItemContents()`: **Added**
* `ConductoroneApi.Experience.ListRequestActivity()`: **Added**
* `ConductoroneApi.Experience.ListReviewItems()`: **Added**
* `ConductoroneApi.Experience.ReassignApproval()`: **Added**
* `ConductoroneApi.Experience.RevokeGrant()`: **Added**
* `ConductoroneApi.Experience.SaveReviewDecisions()`: **Added**
* `ConductoroneApi.Experience.SearchApprovals()`: **Added**
* `ConductoroneApi.Experience.SearchCatalog()`: **Added**
* `ConductoroneApi.Experience.SearchGrants()`: **Added**
* `ConductoroneApi.Experience.SearchReassignCandidates()`: **Added**
* `ConductoroneApi.Experience.SearchRequestTargets()`: **Added**
* `ConductoroneApi.Experience.SearchRequests()`: **Added**
* `ConductoroneApi.Experience.SearchReviews()`: **Added**
* `ConductoroneApi.Experience.SubmitRequestInformation()`: **Added**
* `ConductoroneApi.Experience.SubmitReview()`: **Added**
* `ConductoroneApi.Experience.WithdrawRequest()`: **Added**
* `ConductoroneApi.UserCredentials.List()`: **Added**
* `ConductoroneApi.UserOwnersV2.CreateEntitlementOwner()`: **Removed** (Breaking ⚠️)
* `ConductoroneApi.UserOwnersV2.CreateUserOwner()`: **Removed** (Breaking ⚠️)
* `ConductoroneApi.UserOwnersV2.DeleteEntitlementOwner()`: **Removed** (Breaking ⚠️)
* `ConductoroneApi.UserOwnersV2.DeleteUserOwner()`: **Removed** (Breaking ⚠️)
* `ConductoroneApi.UserOwnersV2.SearchEntitlementOwners()`: **Removed** (Breaking ⚠️)
* `ConductoroneApi.UserOwnersV2.SearchUserOwners()`: **Removed** (Breaking ⚠️)
* `ConductoroneApi.UserOwnersV2.Set()`: **Removed** (Breaking ⚠️)
* `ConductoroneApi.A2Ui.ListSurfaces()`:  `response.Surfaces[].Components[].C1ConnectorConfigForm.ConfigTarget` **Added**
* `ConductoroneApi.AccessReview.Create()`: `response.AccessReview.AccessReview` **Changed**
    - `AutoSubmitPendingOnClose` **Added**
    - `ClosingStartedAt` **Added**
    - `State.Enum(accessReviewStateClosing)` **Added**
* `ConductoroneApi.AccessReview.Get()`: `response.AccessReview.AccessReview` **Changed**
    - `AutoSubmitPendingOnClose` **Added**
    - `ClosingStartedAt` **Added**
    - `State.Enum(accessReviewStateClosing)` **Added**
* `ConductoroneApi.AccessReview.List()`: `response.List[].AccessReview` **Changed**
    - `AutoSubmitPendingOnClose` **Added**
    - `ClosingStartedAt` **Added**
    - `State.Enum(accessReviewStateClosing)` **Added**
* `ConductoroneApi.AccessReview.Update()`: 
  * `request.Request.AccessReviewServiceUpdateRequest.AccessReview` **Changed**
    - `AutoSubmitPendingOnClose` **Added**
    - `State.Enum(accessReviewStateClosing)` **Added**
  * `response.AccessReview.AccessReview` **Changed**
    - `AutoSubmitPendingOnClose` **Added**
    - `ClosingStartedAt` **Added**
    - `State.Enum(accessReviewStateClosing)` **Added**
* `ConductoroneApi.AccessReviewTemplate.Create()`: 
  *  `request.Request.AutoSubmitPendingOnClose` **Added**
  *  `response.AccessReviewTemplate.AutoSubmitPendingOnClose` **Added**
* `ConductoroneApi.AccessReviewTemplate.Get()`:  `response.AccessReviewTemplate.AutoSubmitPendingOnClose` **Added**
* `ConductoroneApi.AccessReviewTemplate.Update()`: 
  *  `request.Request.AccessReviewTemplateServiceUpdateRequest.AccessReviewTemplate.AutoSubmitPendingOnClose` **Added**
  *  `response.AccessReviewTemplate.AutoSubmitPendingOnClose` **Added**
* `ConductoroneApi.AccessConflict.CreateMonitor()`: 
  * `request.Request` **Changed**
    - `Rule` **Added**
    - `Severity` **Added**
  * `response` **Changed**
    - `Rule` **Added**
    - `Severity` **Added**
* `ConductoroneApi.AccessConflict.GetMonitor()`: `response` **Changed**
    - `Rule` **Added**
    - `Severity` **Added**
* `ConductoroneApi.AccessConflict.UpdateMonitor()`: 
  * `request.Request.ConflictMonitorUpdateRequest` **Changed**
    - `Rule` **Added**
    - `Severity` **Added**
  * `response` **Changed**
    - `Rule` **Added**
    - `Severity` **Added**
* `ConductoroneApi.AppUser.List()`:  `response.List[].AppUser.Sources` **Added**
* `ConductoroneApi.AppUser.ListAppUsersForUser()`:  `response.List[].AppUser.Sources` **Added**
* `ConductoroneApi.AppUser.ListOwnedServiceAccounts()`:  `response.List[].AppUser.Sources` **Added**
* `ConductoroneApi.AppUser.Merge()`: **Deprecated**
* `ConductoroneApi.AppUser.Merge()`:  `response.AppUserView.AppUser.Sources` **Added**
* `ConductoroneApi.AppUser.Search()`: 
  * `request.Request` **Changed**
    - `ExcludeSourceAppIds` **Added**
    - `ExcludeSourceConnectorIds` **Added**
    - `SourceAppIds` **Added**
    - `SourceConnectorIds` **Added**
  *  `response.List[].AppUser.Sources` **Added**
* `ConductoroneApi.AppUser.Update()`:  `response.AppUserView.AppUser.Sources` **Added**
* `ConductoroneApi.Apps.Create()`: 
  * `request.Request` **Changed**
    - `LoginUrlVisible` **Added**
    - `LoginUrl` **Added**
  * `response.App` **Changed**
    - `AppOwners[].MergedIntoUserId` **Added**
    - `LoginUrlVisible` **Added**
    - `LoginUrl` **Added**
* `ConductoroneApi.Apps.Get()`: `response.App` **Changed**
    - `AppOwners[].MergedIntoUserId` **Added**
    - `LoginUrlVisible` **Added**
    - `LoginUrl` **Added**
* `ConductoroneApi.Apps.List()`: `response.List[]` **Changed**
    - `AppOwners[].MergedIntoUserId` **Added**
    - `LoginUrlVisible` **Added**
    - `LoginUrl` **Added**
* `ConductoroneApi.Apps.Update()`: 
  * `request.Request.UpdateAppRequest.App` **Changed**
    - `LoginUrlVisible` **Added**
    - `LoginUrl` **Added**
  * `response.App` **Changed**
    - `AppOwners[].MergedIntoUserId` **Added**
    - `LoginUrlVisible` **Added**
    - `LoginUrl` **Added**
* `ConductoroneApi.Connector.Create()`: `response.ConnectorView.Connector` **Changed**
    - `TestingConfigUpdatedAt` **Added**
    - `TestingConfig` **Added**
* `ConductoroneApi.Connector.CreateDelegated()`: `response.ConnectorView.Connector` **Changed**
    - `TestingConfigUpdatedAt` **Added**
    - `TestingConfig` **Added**
* `ConductoroneApi.Connector.Get()`: `response.ConnectorView.Connector` **Changed**
    - `TestingConfigUpdatedAt` **Added**
    - `TestingConfig` **Added**
* `ConductoroneApi.Connector.List()`: `response.List[].Connector` **Changed**
    - `TestingConfigUpdatedAt` **Added**
    - `TestingConfig` **Added**
* `ConductoroneApi.Connector.Update()`: 
  *  `request.Request.ConnectorServiceUpdateRequest.Connector.TestingConfig` **Added**
  * `response.ConnectorView.Connector` **Changed**
    - `TestingConfigUpdatedAt` **Added**
    - `TestingConfig` **Added**
* `ConductoroneApi.Connector.UpdateDelegated()`: 
  *  `request.Request.ConnectorServiceUpdateDelegatedRequest.Connector.TestingConfig` **Added**
  * `response.ConnectorView.Connector` **Changed**
    - `TestingConfigUpdatedAt` **Added**
    - `TestingConfig` **Added**
* `ConductoroneApi.AppUserMergeRules.Get()`: `response.RuleSet.Rules[].Cel` **Changed**
    - `Description` **Added**
    - `DisplayName` **Added**
* `ConductoroneApi.AppUserMergeRules.ResetToDefaults()`: `response.RuleSet.Rules[].Cel` **Changed**
    - `Description` **Added**
    - `DisplayName` **Added**
* `ConductoroneApi.AppUserMergeRules.Update()`: 
  * `request.Request.AppUserMergeRulesServiceUpdateRequest.Rules[].Cel` **Changed**
    - `Description` **Added**
    - `DisplayName` **Added**
  * `response.RuleSet.Rules[].Cel` **Changed**
    - `Description` **Added**
    - `DisplayName` **Added**
* `ConductoroneApi.Edge.Create()`: `response.Edge` **Changed**
    - `EgressRules[].ResponseInspectionProfile` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatGeminiDecisions)` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatOpenaiDecisions)` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatTypesafeSystemone)` **Added**
    - `Inference.Selection.DeadlineOnly` **Added**
    - `Inference.Targets[].CredentialSource.Enum(edgeInferenceCredentialSourceOidcWorkloadIdentity)` **Added**
    - `Inference.Targets[].CustomConnectionId` **Added**
    - `Inference.Targets[].MaxOutputTokens` **Added**
    - `Inference.Targets[].OidcWorkloadIdentity` **Added**
    - `Inference.Targets[].SupportedReasoningEfforts` **Added**
    - `Inference.Targets[].TokenRates` **Added**
    - `Inference.Targets[].VertexChat` **Added**
    - `InferenceConnections` **Added**
    - `ResponseInspectionProfile` **Added**
    - `WorkloadIdentity` **Added**
* `ConductoroneApi.Edge.Get()`: `response.Edge` **Changed**
    - `EgressRules[].ResponseInspectionProfile` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatGeminiDecisions)` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatOpenaiDecisions)` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatTypesafeSystemone)` **Added**
    - `Inference.Selection.DeadlineOnly` **Added**
    - `Inference.Targets[].CredentialSource.Enum(edgeInferenceCredentialSourceOidcWorkloadIdentity)` **Added**
    - `Inference.Targets[].CustomConnectionId` **Added**
    - `Inference.Targets[].MaxOutputTokens` **Added**
    - `Inference.Targets[].OidcWorkloadIdentity` **Added**
    - `Inference.Targets[].SupportedReasoningEfforts` **Added**
    - `Inference.Targets[].TokenRates` **Added**
    - `Inference.Targets[].VertexChat` **Added**
    - `InferenceConnections` **Added**
    - `ResponseInspectionProfile` **Added**
    - `WorkloadIdentity` **Added**
* `ConductoroneApi.Edge.GetEgressTrafficEvent()`: `response.Event` **Changed**
    - `OutcomeClass` **Added**
    - `RequestDiagnostics` **Added**
* `ConductoroneApi.Edge.GetEgressTrafficSummary()`: 
  * `request.Request.Dimension` **Changed**
    - `Enum(tbUsageAttributionDimensionEdge)` **Added**
* `ConductoroneApi.Edge.GetInferenceUsageAttribution()`: 
  * `request.Request.Dimension` **Changed**
    - `Enum(tbUsageAttributionDimensionEdge)` **Added**
  * `response` **Changed**
    - `Rows[].CancelledRequestCount` **Added**
    - `Rows[].FailedRequestCount` **Added**
    - `Rows[].JudgeUnpricedAttemptCount` **Added**
    - `Rows[].OutcomeCounts` **Added**
    - `Totals` **Added**
* `ConductoroneApi.Edge.GetInferenceUsageAttributionRollup()`: 
  * `request.Request.Dimension` **Changed**
    - `Enum(tbUsageAttributionDimensionEdge)` **Added**
  * `response` **Changed**
    - `Rows[].CancelledRequestCount` **Added**
    - `Rows[].FailedRequestCount` **Added**
    - `Rows[].JudgeUnpricedAttemptCount` **Added**
    - `Rows[].OutcomeCounts` **Added**
    - `Totals` **Added**
* `ConductoroneApi.Edge.GetInferenceUsageSummary()`: 
  * `request.Request.Dimension` **Changed**
    - `Enum(tbUsageAttributionDimensionEdge)` **Added**
  * `response` **Changed**
    - `ModelBreakdown[].FirstByte` **Added**
    - `ModelBreakdown[].ObservedCachedInputTokens` **Added**
    - `ModelBreakdown[].ObservedInputTokens` **Added**
    - `ModelBreakdown[].ObservedOutputTokens` **Added**
    - `OutcomeCounts` **Added**
    - `Series[].OutcomeCounts` **Added**
    - `TotalPromptTokens` **Added**
* `ConductoroneApi.Edge.GetInferenceUsageSummaryRollup()`: `response` **Changed**
    - `ModelBreakdown[].FirstByte` **Added**
    - `ModelBreakdown[].ObservedCachedInputTokens` **Added**
    - `ModelBreakdown[].ObservedInputTokens` **Added**
    - `ModelBreakdown[].ObservedOutputTokens` **Added**
    - `Series[].OutcomeCounts` **Added**
    - `TotalPromptTokens` **Added**
* `ConductoroneApi.Edge.List()`: `response.List[]` **Changed**
    - `EgressRules[].ResponseInspectionProfile` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatGeminiDecisions)` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatOpenaiDecisions)` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatTypesafeSystemone)` **Added**
    - `Inference.Selection.DeadlineOnly` **Added**
    - `Inference.Targets[].CredentialSource.Enum(edgeInferenceCredentialSourceOidcWorkloadIdentity)` **Added**
    - `Inference.Targets[].CustomConnectionId` **Added**
    - `Inference.Targets[].MaxOutputTokens` **Added**
    - `Inference.Targets[].OidcWorkloadIdentity` **Added**
    - `Inference.Targets[].SupportedReasoningEfforts` **Added**
    - `Inference.Targets[].TokenRates` **Added**
    - `Inference.Targets[].VertexChat` **Added**
    - `InferenceConnections` **Added**
    - `ResponseInspectionProfile` **Added**
    - `WorkloadIdentity` **Added**
* `ConductoroneApi.Edge.ListEgressTopAgents()`: 
  * `request.Request.Dimension` **Changed**
    - `Enum(tbUsageAttributionDimensionEdge)` **Added**
* `ConductoroneApi.Edge.ListEgressTrafficEvents()`: 
  * `request.Request.Dimension` **Changed**
    - `Enum(tbUsageAttributionDimensionEdge)` **Added**
  * `response.Events[]` **Changed**
    - `OutcomeClass` **Added**
    - `RequestDiagnostics` **Added**
* `ConductoroneApi.Edge.ListInferenceCatalog()`: `response` **Changed**
    - `DiscoveredConnectionModels` **Added**
    - `DiscoveredTargetModels` **Added**
    - `Entries[].Variants[].CredentialSource.Enum(edgeInferenceCredentialSourceOidcWorkloadIdentity)` **Added**
    - `Entries[].Variants[].ModelMaxOutputTokens` **Added**
    - `Entries[].Variants[].NativeFormat.Enum(edgeInferenceNativeFormatGeminiDecisions)` **Added**
    - `Entries[].Variants[].NativeFormat.Enum(edgeInferenceNativeFormatOpenaiDecisions)` **Added**
    - `Entries[].Variants[].NativeFormat.Enum(edgeInferenceNativeFormatTypesafeSystemone)` **Added**
    - `Families[].Models[].ServeOptions[].NativeFormat.Enum(edgeInferenceNativeFormatGeminiDecisions)` **Added**
    - `Families[].Models[].ServeOptions[].NativeFormat.Enum(edgeInferenceNativeFormatOpenaiDecisions)` **Added**
    - `Families[].Models[].ServeOptions[].NativeFormat.Enum(edgeInferenceNativeFormatTypesafeSystemone)` **Added**
* `ConductoroneApi.LocalMcpGovernance.CheckToolCall()`: **Added**
* `ConductoroneApi.Edge.ListInferenceTopTools()`: 
  * `request.Request.Dimension` **Changed**
    - `Enum(tbUsageAttributionDimensionEdge)` **Added**
* `ConductoroneApi.Edge.ListInferenceTrafficEvents()`: 
  * `request.Request.Dimension` **Changed**
    - `Enum(tbUsageAttributionDimensionEdge)` **Added**
  * `response.Events[]` **Changed**
    - `OutcomeClass` **Added**
    - `RequestDiagnostics` **Added**
* `ConductoroneApi.AppUser.Lookup()`: **Added**
* `ConductoroneApi.Edge.ListUsableEdges()`:  `response.Edges[].InferenceRoutes` **Added**
* `ConductoroneApi.CustomRoleRegistry.ListResourceTypes()`: **Added**
* `ConductoroneApi.Edge.PreviewEgressRulesUpdate()`: 
  *  `request.Request.EdgeServicePreviewEgressRulesUpdateRequest.ProposedRules.Rules[].ResponseInspectionProfile` **Added**
* `ConductoroneApi.Edge.Update()`: 
  * `request.Request.EdgeServiceUpdateRequest.Edge` **Changed**
    - `EgressRules[].ResponseInspectionProfile` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatGeminiDecisions)` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatOpenaiDecisions)` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatTypesafeSystemone)` **Added**
    - `Inference.Selection.DeadlineOnly` **Added**
    - `Inference.Targets[].CredentialSource.Enum(edgeInferenceCredentialSourceOidcWorkloadIdentity)` **Added**
    - `Inference.Targets[].CustomConnectionId` **Added**
    - `Inference.Targets[].MaxOutputTokens` **Added**
    - `Inference.Targets[].OidcWorkloadIdentity` **Added**
    - `Inference.Targets[].SupportedReasoningEfforts` **Added**
    - `Inference.Targets[].TokenRates` **Added**
    - `Inference.Targets[].VertexChat` **Added**
    - `InferenceConnections` **Added**
    - `ResponseInspectionProfile` **Added**
    - `WorkloadIdentity` **Added**
  * `response.Edge` **Changed**
    - `EgressRules[].ResponseInspectionProfile` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatGeminiDecisions)` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatOpenaiDecisions)` **Added**
    - `Inference.NativeFormat.Enum(edgeInferenceNativeFormatTypesafeSystemone)` **Added**
    - `Inference.Selection.DeadlineOnly` **Added**
    - `Inference.Targets[].CredentialSource.Enum(edgeInferenceCredentialSourceOidcWorkloadIdentity)` **Added**
    - `Inference.Targets[].CustomConnectionId` **Added**
    - `Inference.Targets[].MaxOutputTokens` **Added**
    - `Inference.Targets[].OidcWorkloadIdentity` **Added**
    - `Inference.Targets[].SupportedReasoningEfforts` **Added**
    - `Inference.Targets[].TokenRates` **Added**
    - `Inference.Targets[].VertexChat` **Added**
    - `InferenceConnections` **Added**
    - `ResponseInspectionProfile` **Added**
    - `WorkloadIdentity` **Added**
* `ConductoroneApi.AppEntitlementRoutingRule.UpdateAppEntitlementRoutingRule()`: 
  *  `request.Request.UpdateAppEntitlementRoutingRuleRequest.UpdateMask` **Added**
* `ConductoroneApi.AppEntitlements.ListAutomationExclusions()`:  `response.List[].User.MergedIntoUserId` **Added**
* `ConductoroneApi.AppEntitlements.ListUsers()`:  `response.List[].AppUser.AppUser.Sources` **Added**
* `ConductoroneApi.AppEntitlementSearch.SearchAppEntitlementsWithExpired()`: `response.List[]` **Changed**
    - `AppUser.Sources` **Added**
    - `User.MergedIntoUserId` **Added**
* `ConductoroneApi.AppEntitlementSearch.SearchGrants()`:  `response.List[].AppEntitlementUserBinding.AppUser.AppUser.Sources` **Added**
* `ConductoroneApi.SessionPolicy.SearchPolicyUsers()`:  `response.Users[].User.MergedIntoUserId` **Added**
* `ConductoroneApi.AppEntitlementOwners.List()`:  `response.List[].MergedIntoUserId` **Added**
* `ConductoroneApi.McpServer.Get()`: `response.McpServer` **Changed**
    - `AutomaticAccessProfileId` **Added**
    - `CustomHeaders` **Added**
    - `LocalMcpDirectMode` **Added**
* `ConductoroneApi.McpServer.List()`: `response.List[]` **Changed**
    - `AutomaticAccessProfileId` **Added**
    - `CustomHeaders` **Added**
    - `LocalMcpDirectMode` **Added**
* `ConductoroneApi.McpServer.ListConnections()`:  `response.List[].UserHeaders` **Added**
* `ConductoroneApi.McpServer.Register()`: 
  *  `request.Request.McpServerServiceRegisterRequest.ExternalConfig.CustomHeader.Headers` **Added**
  * `response.McpServer` **Changed**
    - `AutomaticAccessProfileId` **Added**
    - `CustomHeaders` **Added**
    - `LocalMcpDirectMode` **Added**
* `ConductoroneApi.McpServer.SearchWithToolCount()`: `response.List[].McpServer` **Changed**
    - `AutomaticAccessProfileId` **Added**
    - `CustomHeaders` **Added**
    - `LocalMcpDirectMode` **Added**
* `ConductoroneApi.McpServer.TestConnection()`: 
  *  `request.Request.ExternalConfig.CustomHeader.Headers` **Added**
* `ConductoroneApi.McpServer.Update()`: 
  *  `request.Request.McpServerServiceUpdateRequest.McpServer.LocalMcpDirectMode` **Added**
  * `response.McpServer` **Changed**
    - `AutomaticAccessProfileId` **Added**
    - `CustomHeaders` **Added**
    - `LocalMcpDirectMode` **Added**
* `ConductoroneApi.McpServer.UpdateCredentials()`: 
  *  `request.Request.McpServerServiceUpdateCredentialsRequest.ExternalConfig.CustomHeader.Headers` **Added**
  * `response.McpServer` **Changed**
    - `AutomaticAccessProfileId` **Added**
    - `CustomHeaders` **Added**
    - `LocalMcpDirectMode` **Added**
* `ConductoroneApi.AppOwners.List()`:  `response.List[].MergedIntoUserId` **Added**
* `ConductoroneApi.AppResourceOwners.List()`:  `response.List[].MergedIntoUserId` **Added**
* `ConductoroneApi.Auth.Introspect()`:  `response.CustomRoleActions` **Added**
* `ConductoroneApi.AutomationExecution.GetAutomationExecution()`:  `response.AutomationExecution.LastRetriedAt` **Added**
* `ConductoroneApi.AutomationExecution.ListAutomationExecutions()`:  `response.AutomationExecutions[].LastRetriedAt` **Added**
* `ConductoroneApi.Automation.CreateAutomation()`: `response.Automation` **Changed**
    - `DeletedAt` **Added**
    - `UpdatedAt` **Added**
* `ConductoroneApi.Automation.GetAutomation()`: `response.Automation` **Changed**
    - `DeletedAt` **Added**
    - `UpdatedAt` **Added**
* `ConductoroneApi.Automation.ListAutomations()`: `response.List[]` **Changed**
    - `DeletedAt` **Added**
    - `UpdatedAt` **Added**
* `ConductoroneApi.ConnectorAuthoringActivation.ActivateRevision()`: 
  *  `request.Request.WriteEvidenceTestRunId` **Added**
* `ConductoroneApi.ConnectorCatalog.ConfigurationSchema()`:  `response.FormSchema.Fields[].StringField.TextFieldWithPresets` **Added**
* `ConductoroneApi.Finding.CreateFinding()`: `response.Finding.AccessConflictEvidence` **Changed**
    - `GroupAMatch` **Added**
    - `GroupBMatch` **Added**
* `ConductoroneApi.Finding.CreateFindingTask()`: `response.Finding.AccessConflictEvidence` **Changed**
    - `GroupAMatch` **Added**
    - `GroupBMatch` **Added**
* `ConductoroneApi.Finding.GetFinding()`: `response.Finding.AccessConflictEvidence` **Changed**
    - `GroupAMatch` **Added**
    - `GroupBMatch` **Added**
* `ConductoroneApi.Finding.UpdateFindingAssignee()`: `response.Finding.AccessConflictEvidence` **Changed**
    - `GroupAMatch` **Added**
    - `GroupBMatch` **Added**
* `ConductoroneApi.Finding.UpdateFindingState()`: `response.Finding.AccessConflictEvidence` **Changed**
    - `GroupAMatch` **Added**
    - `GroupBMatch` **Added**
* `ConductoroneApi.FindingSearch.Search()`: `response.List[].AccessConflictEvidence` **Changed**
    - `GroupAMatch` **Added**
    - `GroupBMatch` **Added**
* `ConductoroneApi.PersonalClient.Create()`: 
  *  `request.Request.AllowSourceCidrErrorMessage` **Added**
  *  `response.Client.AllowSourceCidrErrorMessage` **Added**
* `ConductoroneApi.PersonalClient.Get()`:  `response.Client.AllowSourceCidrErrorMessage` **Added**
* `ConductoroneApi.PersonalClient.List()`:  `response.List[].AllowSourceCidrErrorMessage` **Added**
* `ConductoroneApi.PersonalClient.Update()`: 
  *  `request.Request.PersonalClientServiceUpdateRequest.Client.AllowSourceCidrErrorMessage` **Added**
  *  `response.Client.AllowSourceCidrErrorMessage` **Added**
* `ConductoroneApi.Policies.Create()`: 
  * `request.Request.PolicySteps.Map<PolicySteps>.Steps[]` **Changed**
    - `Approval.ApprovalFormSchemaId` **Added**
    - `Approval.DenialFormSchemaId` **Added**
    - `Form.Form.Fields[].StringField.TextFieldWithPresets` **Added**
  * `response.Policy.PolicySteps.Map<PolicySteps>.Steps[]` **Changed**
    - `Approval.ApprovalFormSchemaId` **Added**
    - `Approval.DenialFormSchemaId` **Added**
    - `Form.Form.Fields[].StringField.TextFieldWithPresets` **Added**
* `ConductoroneApi.Policies.Get()`: `response.Policy.PolicySteps.Map<PolicySteps>.Steps[]` **Changed**
    - `Approval.ApprovalFormSchemaId` **Added**
    - `Approval.DenialFormSchemaId` **Added**
    - `Form.Form.Fields[].StringField.TextFieldWithPresets` **Added**
* `ConductoroneApi.Policies.List()`: `response.List[].PolicySteps.Map<PolicySteps>.Steps[]` **Changed**
    - `Approval.ApprovalFormSchemaId` **Added**
    - `Approval.DenialFormSchemaId` **Added**
    - `Form.Form.Fields[].StringField.TextFieldWithPresets` **Added**
* `ConductoroneApi.Policies.Update()`: 
  * `request.Request.UpdatePolicyRequest.Policy.PolicySteps.Map<PolicySteps>.Steps[]` **Changed**
    - `Approval.ApprovalFormSchemaId` **Added**
    - `Approval.DenialFormSchemaId` **Added**
    - `Form.Form.Fields[].StringField.TextFieldWithPresets` **Added**
  * `response.Policy.PolicySteps.Map<PolicySteps>.Steps[]` **Changed**
    - `Approval.ApprovalFormSchemaId` **Added**
    - `Approval.DenialFormSchemaId` **Added**
    - `Form.Form.Fields[].StringField.TextFieldWithPresets` **Added**
* `ConductoroneApi.Reporting.Get()`:  `response.LatestRun.SurfaceSnapshot.Components[].C1ConnectorConfigForm.ConfigTarget` **Added**
* `ConductoroneApi.Reporting.List()`:  `response.List[].LatestRunSummary.SurfaceSnapshot.Components[].C1ConnectorConfigForm.ConfigTarget` **Added**
* `ConductoroneApi.Reporting.Run()`:  `response.Run.SurfaceSnapshot.Components[].C1ConnectorConfigForm.ConfigTarget` **Added**
* `ConductoroneApi.Reporting.Save()`:  `response.Report.LatestRunSummary.SurfaceSnapshot.Components[].C1ConnectorConfigForm.ConfigTarget` **Added**
* `ConductoroneApi.Reporting.Update()`:  `response.Report.LatestRunSummary.SurfaceSnapshot.Components[].C1ConnectorConfigForm.ConfigTarget` **Added**
* `ConductoroneApi.RequestSchema.Create()`: 
  *  `request.Request.Fields[].StringField.TextFieldWithPresets` **Added**
  *  `response.RequestSchema.Form.Fields[].StringField.TextFieldWithPresets` **Added**
* `ConductoroneApi.RequestSchema.Get()`:  `response.RequestSchema.Form.Fields[].StringField.TextFieldWithPresets` **Added**
* `ConductoroneApi.RequestSchema.Update()`: 
  *  `request.Request.RequestSchemaServiceUpdateRequest.RequestSchema.Form.Fields[].StringField.TextFieldWithPresets` **Added**
  *  `response.RequestSchema.Form.Fields[].StringField.TextFieldWithPresets` **Added**
* `ConductoroneApi.RoleMiningManagement.SearchCohortUsers()`:  `response.List[].MergedIntoUserId` **Added**
* `ConductoroneApi.AutomationExecutionSearch.SearchAllAutomationExecutions()`:  `response.List[].AutomationExecution.LastRetriedAt` **Added**
* `ConductoroneApi.AutomationExecutionSearch.SearchAutomationExecutions()`:  `response.List[].AutomationExecution.LastRetriedAt` **Added**
* `ConductoroneApi.AppSearch.Search()`: `response.List[]` **Changed**
    - `AppOwners[].MergedIntoUserId` **Added**
    - `LoginUrlVisible` **Added**
    - `LoginUrl` **Added**
* `ConductoroneApi.AutomationSearch.SearchAutomations()`: `response.List[]` **Changed**
    - `DeletedAt` **Added**
    - `UpdatedAt` **Added**
* `ConductoroneApi.ApiKeySearch.Search()`: `response.List[]` **Changed**
    - `PersonalClient.AllowSourceCidrErrorMessage` **Added**
    - `ServicePrincipalKey.Credential.AllowSourceCidrsErrorMessage` **Added**
* `ConductoroneApi.PersonalClientSearch.Search()`:  `response.List[].AllowSourceCidrErrorMessage` **Added**
* `ConductoroneApi.PolicySearch.Search()`: `response.List[].PolicySteps.Map<PolicySteps>.Steps[]` **Changed**
    - `Approval.ApprovalFormSchemaId` **Added**
    - `Approval.DenialFormSchemaId` **Added**
    - `Form.Form.Fields[].StringField.TextFieldWithPresets` **Added**
* `ConductoroneApi.RequestCatalogSearch.SearchRequestableCredentialOfferings()`: `response.List[]` **Changed**
    - `FixedArgs` **Added**
    - `FixedArgumentDisplayNames` **Added**
    - `InputConfigurationHash` **Added**
    - `RequesterArguments` **Added**
* `ConductoroneApi.SignInPolicy.Create()`: 
  *  `request.Request.SelfEnrollmentWindow` **Added**
  *  `response.SignInPolicy.SelfEnrollmentWindow` **Added**
* `ConductoroneApi.SignInPolicy.Get()`:  `response.SignInPolicy.SelfEnrollmentWindow` **Added**
* `ConductoroneApi.SignInPolicy.List()`:  `response.List[].SelfEnrollmentWindow` **Added**
* `ConductoroneApi.SignInPolicy.Search()`:  `response.List[].SelfEnrollmentWindow` **Added**
* `ConductoroneApi.SignInPolicy.Update()`: 
  *  `request.Request.SignInPolicyServiceUpdateRequest.SignInPolicy.SelfEnrollmentWindow` **Added**
  *  `response.SignInPolicy.SelfEnrollmentWindow` **Added**
* `ConductoroneApi.TaskSearch.Search()`: 
  * `request.Request` **Changed**
    - `AttentionCauses` **Added**
    - `NeedsAttention` **Added**
    - `TaskTypes[].Action.GroupUpdate` **Added**
  * `response.List[]` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.UserSearch.Search()`:  `response.List[].User.MergedIntoUserId` **Added**
* `ConductoroneApi.WorkloadFederation.CreateTrust()`: 
  *  `request.Request.WorkloadFederationServiceCreateTrustRequest.AllowSourceCidrsErrorMessage` **Added**
  *  `response.Trust.AllowSourceCidrsErrorMessage` **Added**
* `ConductoroneApi.WorkloadFederation.GetTrust()`:  `response.Trust.AllowSourceCidrsErrorMessage` **Added**
* `ConductoroneApi.WorkloadFederation.ListTrusts()`:  `response.List[].AllowSourceCidrsErrorMessage` **Added**
* `ConductoroneApi.WorkloadFederation.SearchTrusts()`:  `response.List[].AllowSourceCidrsErrorMessage` **Added**
* `ConductoroneApi.WorkloadFederation.UpdateTrust()`: 
  *  `request.Request.WorkloadFederationServiceUpdateTrustRequest.Trust.AllowSourceCidrsErrorMessage` **Added**
  *  `response.Trust.AllowSourceCidrsErrorMessage` **Added**
* `ConductoroneApi.Principal.Create()`:  `response.ServicePrincipal.User.MergedIntoUserId` **Added**
* `ConductoroneApi.Principal.CreateCredential()`: 
  *  `request.Request.ServicePrincipalServiceCreateCredentialRequest.AllowSourceCidrsErrorMessage` **Added**
  *  `response.Credential.AllowSourceCidrsErrorMessage` **Added**
* `ConductoroneApi.Principal.Get()`:  `response.ServicePrincipal.User.MergedIntoUserId` **Added**
* `ConductoroneApi.Principal.GetCredential()`:  `response.Credential.AllowSourceCidrsErrorMessage` **Added**
* `ConductoroneApi.Principal.List()`:  `response.List[].User.MergedIntoUserId` **Added**
* `ConductoroneApi.Principal.ListCredentials()`:  `response.List[].AllowSourceCidrsErrorMessage` **Added**
* `ConductoroneApi.Principal.Update()`:  `response.ServicePrincipal.User.MergedIntoUserId` **Added**
* `ConductoroneApi.Principal.UpdateCredential()`:  `response.Credential.AllowSourceCidrsErrorMessage` **Added**
* `ConductoroneApi.AiGovernanceSettings.Get()`: `response.AiGovernanceSettings` **Changed**
    - `LocalMcpDirectMode` **Added**
    - `LocalMcpUnknownMode` **Added**
* `ConductoroneApi.AiGovernanceSettings.ListHistory()`: `response.List[].Snapshot` **Changed**
    - `LocalMcpDirectMode` **Added**
    - `LocalMcpUnknownMode` **Added**
* `ConductoroneApi.AiGovernanceSettings.Update()`: 
  * `request.Request.AiGovernanceSettings` **Changed**
    - `LocalMcpDirectMode` **Added**
    - `LocalMcpUnknownMode` **Added**
  * `response.AiGovernanceSettings` **Changed**
    - `LocalMcpDirectMode` **Added**
    - `LocalMcpUnknownMode` **Added**
* `ConductoroneApi.SessionSettings.Get()`:  `response.SessionSettings.ConnectorSource.CustomErrorMessage` **Added**
* `ConductoroneApi.SessionSettings.Update()`: 
  *  `request.Request.SessionSettings.ConnectorSource.CustomErrorMessage` **Added**
  *  `response.SessionSettings.ConnectorSource.CustomErrorMessage` **Added**
* `ConductoroneApi.SystemLog.ListEvents()`: 
  *  `request.Request.ResumeStoredCheckpoint` **Added**
  *  `response.PollingCheckpoint` **Added**
* `ConductoroneApi.Task.CreateActionTask()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.Task.CreateGrantTask()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.Task.CreateOffboardingTask()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.Task.CreateResourceActionTask()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.Task.CreateRevokeTask()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.Task.Get()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.TaskAudit.List()`: `response.List[]` **Changed**
    - `AccountCreated` **Added**
    - `ApprovalInstanceChange.Instance.Approval.ApprovalFormSchemaId` **Added**
    - `ApprovalInstanceChange.Instance.Approval.DenialFormSchemaId` **Added**
    - `ApprovalInstanceChange.Instance.ApprovalForm` **Added**
    - `ApprovalInstanceChange.Instance.Approved.DecisionForm` **Added**
    - `ApprovalInstanceChange.Instance.DenialForm` **Added**
    - `ApprovalInstanceChange.Instance.Denied.DecisionForm` **Added**
    - `ApprovalReassigned.Users[].MergedIntoUserId` **Added**
    - `Source.Enum(sourceServicenow)` **Added**
* `ConductoroneApi.TaskActions.Approve()`: 
  *  `request.Request.TaskActionsServiceApproveRequest.DecisionFormData` **Added**
  * `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.TaskActions.ApproveWithStepUp()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.TaskActions.Close()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.TaskActions.Comment()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.TaskActions.Deny()`: 
  *  `request.Request.TaskActionsServiceDenyRequest.DecisionFormData` **Added**
  * `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.TaskActions.EscalateToEmergencyAccess()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.TaskActions.HardReset()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.TaskActions.ProcessNow()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.TaskActions.Reassign()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.TaskActions.Restart()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.TaskActions.RetryProvisioning()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.TaskActions.SkipStep()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.TaskActions.UpdateGrantDuration()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.TaskActions.UpdateRequestData()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Form.Fields[].StringField.TextFieldWithPresets` **Added**
    - `Task.Policy.Current.Approval.Approval.ApprovalFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.Approval.DenialFormSchemaId` **Added**
    - `Task.Policy.Current.Approval.ApprovalForm` **Added**
    - `Task.Policy.Current.Approval.Approved.DecisionForm` **Added**
    - `Task.Policy.Current.Approval.DenialForm` **Added**
    - `Task.Policy.Current.Approval.Denied.DecisionForm` **Added**
    - `Task.Source` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
    - `Task.Type.Action.GroupUpdate` **Added**
    - `Task.Type.Action.MembershipsDeferredToSync` **Added**
    - `Task.Type.Action.ResourceMaterializationPending` **Added**
    - `Task.Type.Action.Type.Enum(typeGroupUpdate)` **Added**
* `ConductoroneApi.UserAttributeManagement.Create()`: 
  *  `request.Request.DirectoryValues` **Added**
  * `response.Attribute.UserAttributeMapping` **Changed**
    - `DirectoryValues` **Added**
    - `EffectiveDirectoryValues` **Added**
* `ConductoroneApi.UserAttributeManagement.Get()`: `response.Attribute.UserAttributeMapping` **Changed**
    - `DirectoryValues` **Added**
    - `EffectiveDirectoryValues` **Added**
* `ConductoroneApi.UserAttributeManagement.List()`: `response.List[].UserAttributeMapping` **Changed**
    - `DirectoryValues` **Added**
    - `EffectiveDirectoryValues` **Added**
* `ConductoroneApi.UserAttributeManagement.Update()`: 
  *  `request.Request.UserAttributeManagementServiceUpdateRequest.DirectoryValues` **Added**
  * `response.Attribute.UserAttributeMapping` **Changed**
    - `DirectoryValues` **Added**
    - `EffectiveDirectoryValues` **Added**
* `ConductoroneApi.User.Get()`:  `response.UserView.User.MergedIntoUserId` **Added**
* `ConductoroneApi.User.Introspect()`: `response` **Changed**
    - `UnconditionalCustomActions` **Added**
    - `UserView.User.MergedIntoUserId` **Added**
* `ConductoroneApi.User.List()`:  `response.List[].User.MergedIntoUserId` **Added**
* `ConductoroneApi.ConnectorOwnersV2.CreateUserOwner()`:  `response.ConnectorOwnerUser.User.MergedIntoUserId` **Added**
* `ConductoroneApi.ConnectorOwnersV2.GetUserOwner()`:  `response.ConnectorOwnerUser.User.MergedIntoUserId` **Added**
* `ConductoroneApi.ConnectorOwnersV2.SearchUserOwners()`:  `response.List[].User.MergedIntoUserId` **Added**
* `ConductoroneApi.AppEntitlementOwnersV2.CreateUserOwner()`:  `response.AppEntitlementOwnerUser.User.MergedIntoUserId` **Added**
* `ConductoroneApi.AppEntitlementOwnersV2.GetUserOwner()`:  `response.AppEntitlementOwnerUser.User.MergedIntoUserId` **Added**
* `ConductoroneApi.AppEntitlementOwnersV2.SearchUserOwners()`:  `response.List[].User.MergedIntoUserId` **Added**
* `ConductoroneApi.AppOwnersV2.CreateUserOwner()`:  `response.AppOwnerUser.User.MergedIntoUserId` **Added**
* `ConductoroneApi.AppOwnersV2.GetUserOwner()`:  `response.AppOwnerUser.User.MergedIntoUserId` **Added**
* `ConductoroneApi.AppOwnersV2.SearchUserOwners()`:  `response.List[].User.MergedIntoUserId` **Added**
* `ConductoroneApi.AppResourceOwnersV2.CreateUserOwner()`:  `response.AppResourceOwnerUser.User.MergedIntoUserId` **Added**
* `ConductoroneApi.AppResourceOwnersV2.GetUserOwner()`:  `response.AppResourceOwnerUser.User.MergedIntoUserId` **Added**
* `ConductoroneApi.AppResourceOwnersV2.SearchUserOwners()`:  `response.List[].User.MergedIntoUserId` **Added**
* `ConductoroneApi.AppUserOwnersV2.CreateUserOwner()`:  `response.AppUserOwnerUser.User.MergedIntoUserId` **Added**
* `ConductoroneApi.AppUserOwnersV2.SearchUserOwners()`:  `response.List[].User.MergedIntoUserId` **Added**
