# Identified dependencies and the corresponding CQ at Eclipse Foundation

## Compile
* org.jvnet.jaxb2_commons:jaxb2-basics-runtime:jar:1.11.1 -> No CQ so far
* org.slf4j:slf4j-api:jar:1.7.25 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19177
* org.apache.commons:commons-lang3:jar:3.8.1 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19178
* org.apache.httpcomponents:httpclient:jar:4.5.7 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19182
  * org.apache.httpcomponents:httpcore:jar:4.4.11 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19183
  * commons-logging:commons-logging:jar:1.2 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19184
  * commons-codec:commons-codec:jar:1.11 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19185
* commons-io:commons-io:jar:2.6 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19181
* org.apache.velocity:velocity:jar:1.7 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19186
  * commons-collections:commons-collections:jar:3.2.1 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19187
  * commons-lang:commons-lang:jar:2.4 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19188
* org.apache.maven.plugin-tools:maven-plugin-annotations:jar:3.6.0 -> No CQ so far, only 3.5.0
* org.apache.maven:maven-artifact:jar:3.6.0 -> No CQ so far, only 3.5.3
  * org.codehaus.plexus:plexus-utils:jar:3.1.1 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19189 (base CQ for 3.1.0)
* org.apache.maven:maven-compat:jar:3.6.0 -> No CQ so far, only 3.5.3 (all sub deps not covered so far)
* org.apache.maven:maven-core:jar:3.6.0 -> No CQ so far, only 3.5.3 (all sub deps not covered so far)
* org.apache.maven.shared:maven-dependency-tree:jar:3.0.1 -> No CQ so far, only 2.2 (all sub deps not covered so far)
* org.gradle:gradle-core:jar:4.1 -> No CQ so far, are there newer versions?
* org.gradle:gradle-model-core:jar:4.1 -> No CQ so far, are there newer versions?
* org.gradle:gradle-base-services:jar:4.1 -> No CQ so far, are there newer versions?
* org.gradle:gradle-base-services-groovy:jar:4.1 -> No CQ so far, are there newer versions?
* org.gradle:gradle-logging:jar:4.1 -> No CQ so far, are there newer versions?
* org.codehaus.groovy:groovy:jar:2.5.3 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19191 (base CQ for 2.5.2)

## Test
* junit:junit:jar:4.12 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19179
  * org.hamcrest:hamcrest-core:jar:1.3 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19180
* org.assertj:assertj-core:jar:3.11.1 -> CQ (von Max) not fully approved: https://dev.eclipse.org/ipzilla/show_bug.cgi?id=18519
* org.mockito:mockito-core:jar:2.24.0 -> No CQ so far, only 2.23
  * net.bytebuddy:byte-buddy:jar:1.9.7 -> No CQ so far, only 1.9.0
  * net.bytebuddy:byte-buddy-agent:jar:1.9.7 -> No CQ so far, only 1.9.0
  * org.objenesis:objenesis:jar:2.6 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19190
* org.codehaus.plexus:plexus-utils:jar:3.1.1 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19189 (base CQ for 3.1.0)

