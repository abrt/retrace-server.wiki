1. Make sure there are no regressions (easy for me to say, what with there not being any proper tests)
    * Whatever tests exist __*must*__ be passing
    * Pylint warnings __*may*__ be ignored if they only pertain to code style
    * Distribution package builds __*must not*__ be failing
3. Run `tito tag --use-version=x.y.z`, where
    * `x = x + 1; y = 0; z = 0` for __major__ releases (significant changes/new features, backwards compatibility is essentially broken)
    * `y = y + 1; z = 0` for __minor__ releases (backwards-compatible changes/features)
    * `z = z + 1` for __bug-fix__ releases (no changes besides bug fixes)
4. Run `git push <remote>` and `git push <remote> <new-version>`
5. Publish a new release for the tag in https://github.com/abrt/retrace-server/releases/new
6. Packit-as-a-Service should create a PR in dist-git (https://src.fedoraproject.org/rpms/retrace-server) for all active branches, review and merge them
7. Build packages for Fedora and EPEL (note that this command requires Kerberos authentication):  
    `$ packit build --dist-git-branch epel8,f31,f32,master` (update branch names as needed)
8. Create an update in Bodhi:  
    `$ packit create-update --dist-git-branch epel8,f31,f32,master …` (update branch names and pass other arguments as needed, e.g. `--update-notes` and `--update-type`)
9. Write a short overview in https://github.com/abrt/abrt.github.io/