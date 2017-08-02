In your User Settings or Workspace Settings files you can now edit some settings related to the `git merge` command.  
The commands which are available for editing are: 

* `gitMerger.mergeCommandOptions` - Add custom options to run with the `git merge` command, the default value is   
  `["commit", "no-ff"]` and this property takes an array of strings (your options) as a valid value. 
##### Supported options: `["commit","no-commit","ff","no-ff","ff-only","m","s","strategy"]`
 
* `gitMerger.customCommitMessage` - When set to true, the extension will ask you for a custom message to be added 
   to the commit, defaults to `false`. (Adding the `m` option is equal as setting this setting too true)  
* `gitMerger.extendAutoCommitMessage` - When set to true, the user's custom message won't override the auto 
   generated commit message it will be added afterward defaults to `true`.
