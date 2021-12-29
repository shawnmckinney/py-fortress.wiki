# Why PY-Fortress?

Role-Based Access Control (RBAC) APIs for python projects.  The back-end is LDAPv3, an industry standard and proven way of processing security operations and data.  Yes, it would be easier for projects to get started with something simpler, like file-based.  But, there are far too many drawbacks of that approach when in production.

## Why Not Apache Fortress?

We're talking python here and Apache Fortress is written in Java.  Yes, you could deploy the Apache Fortress Rest server in your network and let your python applications communicate with it over HTTP.  That's certainly a viable option and we're not telling you not to do that.  However, from a simplicity standpoint, it's easier, and more efficient to skip the extra hop and communicate directly with the system of record, i.e. LDAP.

## Why Not PY-Fortress

A couple of reasons.  First, it's unproven.  Wait, I though you just told us it's proven?  Well, yes and no.  Certainly, using LDAP to store and process security data is.  Also, the Apache Fortress way of performing authorization by calling APIs is a best practice.  But, this particular python API implementation is still, um, experimental.  It 'should' work and there has been careful thought reviewing and testing the APIs, but to date, it hasn't been used in production (that we know of).  

## So Why Should We Use It?

This one takes a leap of faith.  It's based on the same object and data model as Apache Fortress.  We know we're good there as there are plenty of implementations using it.  It also uses python-ldap toolkit to access LDAP, which is also proven.  But, there'll be some bugs.  You have our commitment that we'll fix them in a timely manner on a best effort basis.  Also, we'll answer your questions on getting started and integrating with python apps.  We'll learn together with the obvious benefit being to you that your application security will be not be haphazard and that it uses an approach that follows best practices.  That's not a guarantee, but it's the best we've got.

--
Shawn