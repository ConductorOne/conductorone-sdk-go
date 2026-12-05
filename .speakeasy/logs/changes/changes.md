## Go SDK Changes:
* `ConductoroneApi.AppUserMergeRules.ListSources()`: **Added**
* `ConductoroneApi.Edge.RefreshInferenceModelDiscovery()`: **Added**
* `ConductoroneApi.AutomationExecutionActions.RetryAutomationExecutions()`: **Added**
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
* `ConductoroneApi.Apps.Create()`:  `response.App.AppOwners[].MergedIntoUserId` **Added**
* `ConductoroneApi.Apps.Get()`:  `response.App.AppOwners[].MergedIntoUserId` **Added**
* `ConductoroneApi.Apps.List()`:  `response.List[].AppOwners[].MergedIntoUserId` **Added**
* `ConductoroneApi.Apps.Update()`:  `response.App.AppOwners[].MergedIntoUserId` **Added**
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
    - `Inference.Targets[].VertexChat` **Added**
    - `InferenceConnections` **Added**
    - `ResponseInspectionProfile` **Added**
* `ConductoroneApi.Edge.Get()`: `response.Edge` **Changed**
    - `EgressRules[].ResponseInspectionProfile` **Added**
    - `Inference.Targets[].VertexChat` **Added**
    - `InferenceConnections` **Added**
    - `ResponseInspectionProfile` **Added**
* `ConductoroneApi.Edge.List()`: `response.List[]` **Changed**
    - `EgressRules[].ResponseInspectionProfile` **Added**
    - `Inference.Targets[].VertexChat` **Added**
    - `InferenceConnections` **Added**
    - `ResponseInspectionProfile` **Added**
* `ConductoroneApi.Edge.ListInferenceCatalog()`: `response` **Changed**
    - `DiscoveredConnectionModels` **Added**
    - `DiscoveredTargetModels` **Added**
* `ConductoroneApi.Edge.ListUsableEdges()`:  `response.Edges[].InferenceRoutes` **Added**
* `ConductoroneApi.Edge.PreviewEgressHostDecision()`: 
  *  `request.Request.EdgeServicePreviewEgressHostDecisionRequest.DraftRules.Rules[].ResponseInspectionProfile` **Added**
  *  `response.ResultingRules.Rules[].ResponseInspectionProfile` **Added**
* `ConductoroneApi.Edge.PreviewEgressRulesUpdate()`: 
  *  `request.Request.EdgeServicePreviewEgressRulesUpdateRequest.ProposedRules.Rules[].ResponseInspectionProfile` **Added**
* `ConductoroneApi.Edge.Update()`: 
  * `request.Request.EdgeServiceUpdateRequest.Edge` **Changed**
    - `EgressRules[].ResponseInspectionProfile` **Added**
    - `Inference.Targets[].VertexChat` **Added**
    - `InferenceConnections` **Added**
    - `ResponseInspectionProfile` **Added**
  * `response.Edge` **Changed**
    - `EgressRules[].ResponseInspectionProfile` **Added**
    - `Inference.Targets[].VertexChat` **Added**
    - `InferenceConnections` **Added**
    - `ResponseInspectionProfile` **Added**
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
* `ConductoroneApi.AppOwners.List()`:  `response.List[].MergedIntoUserId` **Added**
* `ConductoroneApi.AppResourceOwners.List()`:  `response.List[].MergedIntoUserId` **Added**
* `ConductoroneApi.AutomationExecution.GetAutomationExecution()`:  `response.AutomationExecution.LastRetriedAt` **Added**
* `ConductoroneApi.AutomationExecution.ListAutomationExecutions()`:  `response.AutomationExecutions[].LastRetriedAt` **Added**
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
* `ConductoroneApi.RoleMiningManagement.SearchCohortUsers()`:  `response.List[].MergedIntoUserId` **Added**
* `ConductoroneApi.AutomationExecutionSearch.SearchAllAutomationExecutions()`:  `response.List[].AutomationExecution.LastRetriedAt` **Added**
* `ConductoroneApi.AutomationExecutionSearch.SearchAutomationExecutions()`:  `response.List[].AutomationExecution.LastRetriedAt` **Added**
* `ConductoroneApi.AppSearch.Search()`:  `response.List[].AppOwners[].MergedIntoUserId` **Added**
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
  * `response.List[]` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.UserSearch.Search()`:  `response.List[].User.MergedIntoUserId` **Added**
* `ConductoroneApi.Principal.Create()`:  `response.ServicePrincipal.User.MergedIntoUserId` **Added**
* `ConductoroneApi.Principal.Get()`:  `response.ServicePrincipal.User.MergedIntoUserId` **Added**
* `ConductoroneApi.Principal.List()`:  `response.List[].User.MergedIntoUserId` **Added**
* `ConductoroneApi.Principal.Update()`:  `response.ServicePrincipal.User.MergedIntoUserId` **Added**
* `ConductoroneApi.SystemLog.ListEvents()`: 
  *  `request.Request.ResumeStoredCheckpoint` **Added**
  *  `response.PollingCheckpoint` **Added**
* `ConductoroneApi.Task.CreateActionTask()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.Task.CreateGrantTask()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.Task.CreateOffboardingTask()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.Task.CreateResourceActionTask()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.Task.CreateRevokeTask()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.Task.Get()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.TaskAudit.List()`:  `response.List[].ApprovalReassigned.Users[].MergedIntoUserId` **Added**
* `ConductoroneApi.TaskActions.Approve()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.TaskActions.ApproveWithStepUp()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.TaskActions.Close()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.TaskActions.Comment()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.TaskActions.Deny()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.TaskActions.EscalateToEmergencyAccess()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.TaskActions.HardReset()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.TaskActions.ProcessNow()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.TaskActions.Reassign()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.TaskActions.Restart()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.TaskActions.RetryProvisioning()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.TaskActions.SkipStep()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.TaskActions.UpdateGrantDuration()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.TaskActions.UpdateRequestData()`: `response.TaskView` **Changed**
    - `Attention` **Added**
    - `CredentialIssuePath` **Added**
    - `Task.Type.Action.CredentialIssue.FixedArgs` **Added**
* `ConductoroneApi.User.Get()`:  `response.UserView.User.MergedIntoUserId` **Added**
* `ConductoroneApi.User.Introspect()`:  `response.UserView.User.MergedIntoUserId` **Added**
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
* `ConductoroneApi.UserOwnersV2.CreateUserOwner()`:  `response.UserOwnerUser.User.MergedIntoUserId` **Added**
* `ConductoroneApi.UserOwnersV2.SearchUserOwners()`:  `response.List[].User.MergedIntoUserId` **Added**
