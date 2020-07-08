|BEP 6| Branching and Milestones|
|------|---------------------------|
|Authors| Mateusz Paprocki, Bryan Van de Ven |
|Status| WIP |
|Discussion| https://github.com/bokeh/bokeh/issues/10177 |

This document defines the process for how branches and milestones are used in Bokeh core development. 

# Definitions

<dl>
  <dt>Base Branch</dt>
  <dd><tt>branch-x.y</tt> A permanent branch for a release level that is the basis for releases, e.g <tt>branch-2.2</tt></dd>

  <dt>Major Release</dt>
  <dd><tt>x.0.0</tt> Infrequent, irregular releases with major changes, including breaking changes, e.g <tt>3.0.0</tt></dd>
  
  <dt>Minor Release</dt>
  <dd><tt>x.y.0</tt> Regular releases every 4-6 weeks, with new features and bugfixes, but no breaking changes, e.g <tt>2.2.0</tt></dd>
    
  <dt>Patch Release</dt>
  <dd><tt>x.y.z</tt> Ad-hoc releases for high-priority bug fixes, e.g <tt>2.2.1</tt></dd>

  <dt>Release Branch</dt>
  <dd><tt>release-x.y.z</tt> A temporary branch created to collect final release updates, e.g. <tt>release-2.2.1</tt></dd>

  <dt>Release Level</dt>
  <dd><tt>x.y</tt> The version up to minor release, e.g. <tt>2.2</tt></dd>
</dl>

# Branches

# Milestones

# Revisions

Changes to this document, including updates to the Core Team membership, shall be recorded below:

|Date| Change|
|------|---------------------------|
