# Repository handling

1. Create a branch by suffixing the base version with the issue number:
```
    $ git checkout -b zapata-0.9.9-issue-12
```
2. Work on your patch
3. Push your patch
4. Create a pull request by comparing the issue branch against the base version branch
5. Request for a peer-review from a team mate
6. After approval, merge with the base version branch 

# Code formatting

1. Make the changes in the source tree.
2. After adding - `git add` - and before committing, run
```
    $ clang-format -i -style=file $(git status -s | grep -v -F 'D ' | grep -E "*\.cpp|*\.h" | awk '{print $2}')
```
