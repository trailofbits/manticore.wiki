### To release Manticore

1. **Merge a PR bumping the version number**. Use find & replace to make sure you do this in setup.py and any other files where it's referenced. Update CHANGELOG.md with the version being released. Conventional commit message is "Manticore x.y.z". 
    - In the changelog don't forget to **update the number in the "unreleased" line** and check the date is correct.

2. Based on external contribution activity in this last release, send [Amelia's replacement] external contributors, emails, and links to their prs/contributions, indicating their size (small, medium, large).

3. Draft a new release from the [release page](https://github.com/trailofbits/manticore/releases).
    - Under "Choose a tag", type in the new version number, and choose "Create a new tag x.x.x on publish"
    - Make sure `master` is selected under "Target"
    - Paste the most recent changelog entry into the description field

4. Publish the Release **(Not Reversible)**
    - Press the "Publish" button on the release page
    - Wait for the CI to complete. [This workflow](https://github.com/trailofbits/manticore/releases) automatically runs the tests and uploads to PyPI after they pass. 

5. Check that readthedocs documentation was generated correctly https://manticore.readthedocs.io/en/latest/

## Tips

Use the Github diff links to see all the commits between the last release and now, e.g. https://github.com/trailofbits/manticore/compare/0.1.3...HEAD

## Resources

- https://packaging.python.org/tutorials/distributing-packages/
- http://python-packaging.readthedocs.io/en/latest/index.html
- http://python-packaging.readthedocs.io/en/latest/minimal.html#publishing-on-pypi
