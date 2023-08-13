
# Release Notes - All-in-One Snippet Master Extension (Version 1.4.0)

## What's New

### Git Log Beautify
Description: Git log with more visibility. Using `--graph` and `--format`, you can quickly get a summary view of git commits in your project.
Snippet:
```
git log --graph --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%an%C(reset)%C(bold yellow)%d%C(reset) %C(dim white)- %s%C(reset)' --all
```

### Git Stat
Description: Using the `--stat` flag, you can see the commit summary along with the files that changed and details on how they changed.
Snippet:
```
git show <commit> --stat
```

### Git Config
Description: Useful Git config commands to set user email, name, and check all configurations.
Snippet:
```
git config --global user.email "email@gmail.com"
git config --global user.name "your username"
git config -l //to check all the config is set or not
```

### Git Status Only Modified
Description: Display git status for only modified files.
Snippet:
```
git ls-files -m //git status only modified files
```

### Git Author Reset Entire Project History
Description: Reset the author for the entire project history.
Snippet:
```
git rebase -r --root --exec 'git commit --amend --no-edit --reset-author'
```

### Git Author Reset Single Commit
Description: Reset the author for a single commit.
Snippet:
```
git commit --amend --no-edit --reset-author
```

### Generate SSH Key
Description: Generate an SSH Key for secure communication with your repository.
Snippet:
```
ssh-keygen -t ed25519 -C 'your_email@example.com'
```

### Show All Branches (Local and Remote)
Description: List all branches, including local and remote branches.
Snippet:
```
git branch --all
```

### Clear Git Cache
Description: Remove the cache in Git (useful for refreshing ignored files).
Snippet:
```
git rm -rf --cached .
```

### Git Rename Branch
Description: Rename a branch in the local Git repository.
Snippet:
```
git branch -m <oldname> <newname>
```

### Git Add Remote Origin
Description: Add a remote origin URL to your Git repository.
Snippet:
```
git remote add origin <url of your repository>
```

### Git Update Remote Origin
Description: Update the remote origin URL for your Git repository.
Snippet:
```
git remote set-url origin <url of your repository>
```

### Preview and Apply Git Patch
Description: Preview and apply a Git patch with various options. See [here](https://git-scm.com/docs/git-apply) for more info.
Snippet:
```
# Display stats of changes in the patch
git apply --stat <patch_file>

# Perform a dry run to detect errors
git apply --check <patch_file>

# Preview patch application with detailed information
git apply --verbose <patch_file> > patch_preview.txt

# Apply the patch and handle whitespace issues
git apply --reject --whitespace=fix <patch_file>

# If necessary, manually apply the patch and create reject files
# git apply <patch_file>
# In case of errors, generate reject files and references for changes not applied
# git apply --reject <patch_file>
```

### Delete GitHub Branch
Description: Delete a branch from GitHub.
Snippet:
```
git push origin --delete <branch_name>
```

### Delete Local Branch
Description: Delete a branch from the local repository.
Snippet:
```
# Delete a local branch that has been fully merged
git branch -d <local_branch>

# Delete a local branch forcefully, including unmerged/unpushed commits
git branch -D <local_branch>
```

### Merge Multiple Commits
Description: Merge multiple commits into a single commit using interactive rebase.
Snippet:
```
# Start an interactive rebase for the last n commits
git rebase -i HEAD~<commit_count>

# In the interactive rebase editor, change 'pick' to 'squash' or 's' for commits you want to merge
# Save and exit the editor
git push origin <branch_name>
```

### List Changed Files Between Commits
Description: List all the changed files between two commits using 'git diff'.
Snippet:
```
git diff --name-only <start-commit>..<end-commit>
```

# Release Notes - All-in-One Snippet Master Extension (Version 1.3.0)

## What's New

### Added Docker Snippets
We've added a new set of Docker-related snippets to help you manage your Docker containers more efficiently. These snippets cover various common Docker commands for container management, creating Docker images, pushing them to AWS ECR, sharing Docker images, and more.
Sure! Here are all the added shell snippets with their prefixes:

#### Docker Commands (_docker)
Description: Docker commands for container management.

Snippet:
```
docker ps -a | grep geoms
docker logs <containerid>
docker exec -it <containerid> /bin/bash
```

#### Create Docker Image from Container (_create docker image)
Description: Create a new Docker image from a running container.

Snippet:
```
docker ps
docker commit <container_id_or_name> <image_name>:<tag>
```

#### Push Docker Image to AWS ECR (_push docker image to aws ECR)
Description: Push your Docker container to AWS Container Registry (ECR).

Snippet:
```
docker tag <image_name> <aws_account_id>.dkr.ecr.<region>.amazonaws.com/<repository_name>:<tag>
docker push <aws_account_id>.dkr.ecr.<region>.amazonaws.com/<repository_name>:<tag>
```

#### Share Docker Image Locally (_share image)
Description: Share the Docker image without pushing to AWS ECR.

Snippet:
```
docker save -o <output_file.tar> <image_name>:<tag>
```

#### Load Docker Image from Local File (_load image)
Description: Import or pull the Docker image from the local system.

Snippet:
```
docker load -i <input_file.tar>
```

#### Docker Run with Your Project Name and Image (_docker_run_project)
Description: Run a Docker container with your project name and image.

Snippet:
```
docker run -it --name REPLACE_WITH_YOUR_PROJECT_NAME PASTE_YOUR_IMAGE_NAME
```

#### Docker Pull CentOS Image (_docker_pull_centos)
Description: Pull the latest CentOS image from Docker Hub.

Snippet:
```
docker pull centos
```

#### Docker Run CentOS Container (_docker_run_centos)
Description: Run an interactive CentOS container named 'mycentos'.

Snippet:
```
docker run -it --name mycentos centos
```

#### Update SSH Config (_update_ssh_config)
Description: If you are facing issues connecting via SSH in the command-line due to compatibility with older systems, you can update SSH configuration with ssh-rsa algorithms.

Snippet:
```
sudo vi /etc/ssh/ssh_config
# Add these two lines at the end
HostkeyAlgorithms +ssh-rsa
PubkeyAcceptedAlgorithms +ssh-rsa
```

#### Tail Logs (_tail logs)
Description: Tail multiple log files. This command will run `sudo tail -f` for the four specified log files, allowing you to monitor them in real-time.

Snippet:
```
sudo tail -f /var/log/messages /var/log/pictometry-logger.log /var/log/httpd/error_log /var/log/httpd/ssl_error_log
```

#### Fix SSL Certificates Issue (_fix ssl)
Description: If you are facing SSL certificates issues, this snippet will help you resolve them.

Snippet:
```
cd /etc/pki/tls/certs
sudo curl https://curl.se/ca/cacert.pem -o ca-bundle.crt -k
```

#### Enable Apache Module (_enable apache module)
Description: Enable an Apache module on your Ubuntu system using the `a2enmod` command.

Snippet:
```
sudo a2enmod TYPE_YOUR_MOUDLE_NAME
```

#### Create Symbolic Link for Apache (_apache symlink)
Description: Create a symbolic link between /etc/apache2/conf.d and /etc/apache2/sites-enabled.

Snippet:
```
sudo ln -s /etc/apache2/conf.d /etc/apache2/sites-enabled/
```

#### Mount Remote Directory in Linux (_mount_remote_directory)
Description: Mount a remote directory from a server to a local mount point in Linux.

Snippet:
```
sudo mount serverIP_OR_DOMAIN_NAME:/share/path/ /mnt/local/directory/path/
```

#### Yum List (First 10 Packages) (_yum_list)
Description: Display the first 10 packages available in the Yum package manager.

Snippet:
```
yum list | head -n 10
```

#### Disk Space Usage (_disk_space_usage)
Description: Display disk space usage of all mounted filesystems in a human-readable format.

Snippet:
```
df -h
```

#### List Block Devices (_lsblk)
Description: List information about all available block devices (disks) connected to the system.

Snippet:
```
lsblk
```

#### Resize Filesystem (_resize_filesystem)
Description: Resize the filesystem on the specified device (/dev/xvda1 in this example) after resizing the underlying partition.

Snippet:
```
sudo resize2fs /dev/xvda1
```

#### Replace Text in File with sed (_sed_replace_text)
Description: Replace 'old_text' with 'new_text' in the specified 'your_file_name' using sed.

Snippet:
```
sed -i 's/old_text/new_text/g' your_file_name
```

#### Yum Search for Python27-pip Package (_yum_search_python27-pip)
Description: Search for the 'python27-pip' package using Yum package manager.

Snippet:
```
yum search python27-pip
```

#### Install VSCE (_install_vsce)
Description: Install VS Code Extension Manager (VSCE) globally using Node.js package manager (npm).

Snippet:
```
npm install -g @vscode/vsce
```

#### Package VS Code Extension (_package_extension)
Description: Package the VS Code extension into a .vsix file for publishing.

Snippet:
```
vsce package
```

#### Publish VS Code Extension with Token (_publish_extension_token)
Description: Publish the VS Code extension to the VS Code Marketplace using a Personal Access Token (VSCE_TOKEN).

Snippet:
```
vsce publish -p VSCE_TOKEN
```
Note: Replace `VSCE_TOKEN`, `<your_file_name>`, `<image_name>:<tag>`, and `<type username>` with the appropriate values when using the snippets.


Note: Replace `TYPE_YOUR_MOUDLE_NAME`, `<container_id_or_name>`, `<image_name>`, `<aws_account_id>`, `<region>`, `<repository_name>`, `<tag>`, `<output_file.tar>`, `<input_file.tar>`, `<containerid>`, `<image_name>:<tag>`, `<source>`, `<destination>`, `<output_file.tar>`, `<input_file.tar>`, `<aws_account_id>.dkr.ecr.<region>.amazonaws.com/<repository_name>:<tag>`, `<aws_account_id>.dkr.ecr.<region>.amazonaws.com/<repository_name>:<tag>`, `<output_file.tar>`, `<input_file.tar>`, `<type username>`, `<image_name>:<tag>`, VSCE_TOKEN, <your_file_name>, <image_name>:<tag>, <type username> and `<your_file_name>` with the appropriate values when using the snippets.

# Release Notes - All-in-One Snippet Master Extension (Version 1.2.1)

## What's Changed
- Release v1.2.0 by @pankajcs033 in Pull Request #28
- Full Changelog: [v1.2.0...v1.2.1](https://github.com/snippetmaster/snippets/compare/v1.2.0...v1.2.1)

### New Features
- Added new snippets for customizing the WordPress admin interface.
- Implemented functionality to hide and show custom menu items from the sidebar.
- Enabled the ability for ninjas to access and interact with other user roles without requiring a third-party plugin.
- Introduced new videos demonstrating how to contribute to Snippet Master.
- Included guidelines on how to release packages in Snippet Master.
- Expanded support for multiple languages.

### Bug Fixes
- Resolved the documentation table content issue.

### Improvements
- Updated documentation to reflect the latest changes and improvements.
- Implemented UI-related changes for a more intuitive user experience.

## Wordpress Snippets

| Prefix                                | Description                                                                                       |
|---------------------------------------|---------------------------------------------------------------------------------------------------|
| _hide_meta_boxes                      | Hide specific meta boxes for non-administrator users.                                            |
| _change_admin_menu_name               | Rename the Dashboard menu name.                                                                  |
| _remove_custom_column                 | Remove specific columns from a table. Replace 'column_key' with the key of the column you want to remove. |
| _unset_default_dashboard_widgets      | Unset all default widgets from the dashboard.                                                   |
| _custom_remove_admin_footer           | Remove version information from admin footer and display custom text.                           |
| _custom_remove_admin_bar_comments     | Remove comments from the admin bar.                                                             |
| _hide_admin_bar                       | Hide the admin bar.                                                                             |
| _custom_admin_footer_text             | Add custom footer text to the admin area.                                                       |
| _remove_wordpress_version_footer      | Remove the update footer or default WordPress version from the admin area.                     |
| _remove_screen_options                | Show screen options based on user capability. It means by super admin current_user_can('manage_options'). |
| _hide_screen_options                  | Hide screen options for all users except super admin.                                           |
| _change_admin_bar_title               | Change the welcome title in the top bar of the admin area from 'Howdy' to 'Hello'.              |
| _remove_new_button_admin              | Remove the '+ New' button from the top bar in the admin site.                                   |
| _remove_wordpress_logo                | Remove the WordPress logo from the admin bar.                                                   |
| _restrict_user_access                 | Restrict user access to specific pages based on their role.                                      |
| _custom_restrict_admin_menus          | Restrict specific admin menus for non-admin users.                                              |
| _custom_ninja_forms_submissions_permissions | Customize permissions for Ninja Forms submissions based on user capabilities.            |
| _custom_ninja_forms_all_permissions   | Customize permissions for Ninja Forms admin menus and API actions based on user capabilities.  |

## Contributors
- [@msrajawat298](https://github.com/msrajawat298)
- [@pankajcs033](https://github.com/pankajcs033)

## Installation
- Download the latest release from the [Releases](https://github.com/snippetmaster/snippets/releases) page.
- Extract the downloaded ZIP file to your plugins directory.
- Activate the "Snippet Master" plugin from the WordPress admin dashboard.

## Getting Started
- Refer to the documentation for detailed instructions on using the shell snippets: [Snippet Master Docs](https://snippetmaster.com/docs).

## Support and Feedback
- For any issues or questions, please open a new [issue](https://github.com/snippetmaster/snippets/issues).
- We welcome your feedback and contributions! See the guidelines for [contributing](https://github.com/snippetmaster/snippets/blob/main/CONTRIBUTING.md).
