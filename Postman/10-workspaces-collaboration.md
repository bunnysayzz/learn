# Workspaces and Collaboration

## What are Workspaces?

Workspaces in Postman allow you to:
- Organize collections and APIs
- Collaborate with team members
- Share resources securely
- Manage access permissions
- Keep work separate and organized
- Sync across team members

## Workspace Types

### Personal Workspace
- For individual use
- Only you can access
- Free for all users
- Good for personal projects

### Team Workspace
- For team collaboration
- Invite team members
- Shared collections and environments
- Requires team plan (paid)
- Real-time collaboration

### Partner Workspace
- For external collaboration
- Share with partners/clients
- Controlled access
- Requires specific permissions

## Creating a Workspace

### Create Personal Workspace
1. Click workspace dropdown in top-left
2. Click "New Workspace"
3. Select "Personal"
4. Enter workspace name
5. Create

### Create Team Workspace
1. Click workspace dropdown
2. Click "New Workspace"
3. Select "Team"
4. Enter workspace name
5. Invite team members
6. Create

## Managing Workspaces

### Switch Workspaces
1. Click workspace dropdown
2. Select workspace from list
3. Collections and environments switch automatically

### Workspace Settings
1. Click workspace dropdown
2. Click "Settings" next to workspace
3. Configure:
   - Workspace name
   - Description
   - Visibility
   - Member permissions

### Delete Workspace
1. Click workspace dropdown
2. Click "Settings"
3. Click "Delete Workspace"
4. Confirm deletion

## Team Collaboration

### Inviting Team Members
1. Open team workspace
2. Click "Invite" button
3. Enter email addresses
4. Set role (Admin, Member, Viewer)
5. Send invitation

### Member Roles

**Admin**
- Full access to all resources
- Can invite/remove members
- Can manage workspace settings
- Can delete workspace

**Member**
- Can create and edit collections
- Can create and edit environments
- Can invite others (if allowed)
- Cannot delete workspace

**Viewer**
- Read-only access
- Can view collections and environments
- Cannot make changes
- Cannot invite others

### Managing Members
1. Click workspace dropdown
2. Click "Members"
3. View all members
4. Change roles
5. Remove members

## Sharing Collections

### Share within Workspace
Collections in team workspace are automatically shared with all members.

### Share via Link
1. Right-click on collection
2. Select "Share"
3. Copy shareable link
4. Send link to team members

### Share with Specific People
1. Right-click on collection
2. Select "Share"
3. Enter email addresses
4. Set permissions (View, Edit)
5. Send invitation

### Publish to API Network
1. Right-click on collection
2. Select "Publish to API Network"
3. Add API details
4. Publish for public or private access

## Sharing Environments

### Share Environment
1. Click "Environments" in sidebar
2. Click "..." next to environment
3. Select "Share"
4. Enter email addresses
5. Send invitation

### Environment Permissions
- **View**: Can see environment variables
- **Edit**: Can modify environment variables
- **Admin**: Full control

## Real-time Collaboration

### Live Updates
- Changes sync immediately
- See who's viewing
- Real-time notifications
- Conflict resolution

### Activity Feed
1. Click "Activity" in sidebar
2. View recent changes
3. See who made changes
4. Track collaboration history

### Comments
1. Open a collection or request
2. Click "Comments" icon
3. Add comments
4. Mention team members with @
5. Get notifications

## Version Control

### Collection History
1. Right-click on collection
2. Select "View history"
3. See all versions
4. Compare versions
5. Restore previous version

### Branching (Team Plan)
- Create branches for experiments
- Merge changes when ready
- Resolve conflicts
- Maintain main branch

### Forking
1. Right-click on collection
2. Select "Fork"
3. Create your own copy
4. Make changes independently
5. Propose changes back

## Best Practices

### Workspace Organization
- Create separate workspaces for different projects
- Use descriptive workspace names
- Keep related collections together
- Archive old workspaces

### Team Management
- Invite only necessary team members
- Assign appropriate roles
- Review member access regularly
- Remove former team members

### Collection Management
- Use folders for organization
- Add descriptions to collections
- Document important changes
- Keep collections focused

### Sharing
- Share only what's necessary
- Use appropriate permissions
- Document shared resources
- Communicate changes to team

### Version Control
- Commit changes regularly
- Use meaningful commit messages
- Review changes before merging
- Keep backup of important versions

## Collaboration Workflows

### Feature Development
1. Create branch from main collection
2. Develop new endpoints
3. Test thoroughly
4. Create pull request
5. Review with team
6. Merge to main

### API Review
1. Share collection with team
2. Add comments for feedback
3. Discuss in comments
4. Make revisions
4. Approve and publish

### Onboarding New Team Members
1. Invite to workspace
2. Share relevant collections
3. Provide documentation
4. Walk through examples
5. Grant appropriate permissions

### External Collaboration
1. Create partner workspace
2. Share specific collections
3. Set view-only permissions
4. Document API contracts
5. Monitor access

## Security Best Practices

### Access Control
- Use principle of least privilege
- Review permissions regularly
- Remove access when no longer needed
- Use separate environments for secrets

### Sensitive Data
- Never commit API keys to shared collections
- Use environment variables for secrets
- Use private workspaces for sensitive projects
- Rotate credentials regularly

### Audit
- Monitor activity feed
- Review member access
- Track collection changes
- Audit shared resources

## Integrations

### Git Integration
1. Connect workspace to Git repository
2. Sync collections with Git
3. Use Git for version control
4. Collaborate via pull requests

### Slack Integration
1. Connect workspace to Slack
2. Get notifications for changes
3. Share collections in Slack
4. Collaborate in channels

### Jira Integration
1. Connect workspace to Jira
2. Link collections to Jira tickets
3. Track API development
4. Update status automatically

## Practice Exercise

1. Create a team workspace
2. Invite a team member (or create test account)
3. Create a collection in the workspace
4. Add team member as collaborator
5. Make changes and observe real-time sync
6. Add comments to collection
7. View activity feed
8. Create a fork of the collection
9. Share an environment with team member

## Tips

- Use workspaces to separate projects
- Invite team members selectively
- Use appropriate roles and permissions
- Document shared resources
- Communicate changes to team
- Use comments for feedback
- Review activity feed regularly
- Keep sensitive data in private workspaces
- Use version control for important collections
- Archive unused workspaces

---
*Last updated: April 2026*
