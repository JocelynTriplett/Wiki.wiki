# Delete local branches

Delete a single branch:    
`git branch -D "branch-to-delete"`   
Delete all local branches except 'main':   
`git branch | grep -v "main" | xargs git branch -D`  
Delete all local branches except 'main' and others:    
`git branch | grep -v "main" | grep -v "branch-to-keep" | ... | xargs git branch -D`  

# Show files changed in a commit 
`git show --stat SHA`