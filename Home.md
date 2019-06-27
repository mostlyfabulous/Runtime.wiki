Welcome to the CPSC436I-Project wiki!

Use this command to remove all references to the config file in every branch as well as delete the file (will not delete file locally). Remember to add the config.js file to your .gitignore file.

` git filter-branch --force --index-filter \ 'git rm --cached --ignore-unmatch ./config.js' \--prune-empty --tag-name-filter cat -- --all
`

Using React transitions (https://reactjs.org/docs/animation.html) is neat but has issues when component unmounts and transitions out, see: https://github.com/reactjs/react-transition-group/issues/303