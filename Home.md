Welcome to the EC-Admin wiki!

# TODO
- procedure to sync multiple Artifact Repositories
- Add copyProjectToProduction UI to EC-Admin
 - This has been written but it's in a different project. Those 2 needs to be merged
* Performance metrics
 * Add average job length
 * Add longest job length
* Job Cleanup
 * it should run on all workspaces
* RemoveParameter
 * solve the issues described by http://ask.electric-cloud.com/questions/2959/remove-mandatory-parameter-from-called-sub-procedure
* deleteUsers
 * Deleting a user seem to leave a trail in the system of orphaned objects.
 * Need to create a script that looks for where they are mentioned in ACLs and owners and get them changed.
 * It would seem if there mentioned in an ACL, then we could just delete that no issue, but if they were the only owner, then we would have lost artifacts. If they were the owner of an object, like an email notifier, we would have to make that owned by someone else.
