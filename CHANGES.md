# Changelog

<!--
   You should *NOT* be adding new change log entries to this file.
   You should create a file in the news directory instead.
   For helpful instructions, please see:
   https://github.com/plone/plone.releaser/blob/master/ADD-A-NEWS-ITEM.rst
-->

<!-- towncrier release notes start -->

## 2.0.0 (2026-12-22)


### Breaking changes

- Update for Plone 6.0-6.3 only, and require Python 3.9 or higher.  @gforcada 


### Internal

- Configure package with `plone.meta` @plone 
- Move project metadata to `pyproject.toml` @gforcada 
- Use PEP 420 namespace packages @gforcada 

## 1.1 (2016-11-17)

New features:

- Publish objects when their containers are only accessible for admins.
  You do that with ``security.declareObjectProtected(ManagePortal)``.
  This fixes setting permissions for a workflow state.
  You can turn this off by setting the new option
  ``EXPERIMENTAL_PUBLISH_TRAVERSE_ACCEPT_IF_ONLY_FOR_ADMINS``
  to false.
  @mauritsvanrees

Bug fixes:

- Added ``test`` extra and improved code quality of package,
  with help of plone.app.codeanalysis.
  @mauritsvanrees


## 1.0 (2016-09-28)

- Initial release @mauritsvanrees
