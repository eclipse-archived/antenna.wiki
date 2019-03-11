# Identified dependencies and the corresponding CQ at Eclipse Foundation

## Compile

### CQ opened for exact match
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
* com.fasterxml.jackson.core:jackson-databind:jar:2.9.8 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19198
  * com.fasterxml.jackson.core:jackson-annotations:jar:2.9.8 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19199
  * com.fasterxml.jackson.core:jackson-core:jar:2.9.8 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19200
* org.springframework:spring-web:jar:5.1.2.RELEASE -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19203
  * org.springframework:spring-beans:jar:5.1.2.RELEASE -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19204
  * org.springframework:spring-core:jar:5.1.2.RELEASE -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19205
  * org.springframework:spring-jcl:jar:5.1.2.RELEASE -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19206

### CQ opened for related version
* org.codehaus.plexus:plexus-utils:jar:3.1.1 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19189 (base CQ for 3.1.0)
* org.codehaus.groovy:groovy:jar:2.5.3 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19191 (base CQ for 2.5.2)
* com.fasterxml.jackson.dataformat:jackson-dataformat-yaml:jar:2.9.8 -> http://dev.eclipse.org/ipzilla/show_bug.cgi?id=19201 (base CQ for 2.9.7)
  * org.yaml:snakeyaml:jar:1.23 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19202
* org.springframework.hateoas:spring-hateoas:jar:0.25.0.RELEASE -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19207
  * org.springframework:spring-aop:jar:4.3.18.RELEASE -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19208 (base CQ for 4.3.12)
  * org.springframework:spring-context:jar:4.3.18.RELEASE -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19209 (base CQ for 4.3.12)
  * org.springframework:spring-expression:jar:4.3.18.RELEASE -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19210 (base CQ for 4.3.12)
  * org.springframework:spring-webmvc:jar:4.3.18.RELEASE -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19211 (base CQ for 4.3.7)

### CQ not opened, related CQ exists
* org.apache.maven.plugin-tools:maven-plugin-annotations:jar:3.6.0 -> No CQ so far, only 3.5.0
* org.apache.maven:maven-artifact:jar:3.6.0 -> No CQ so far, only 3.5.3
* org.apache.maven:maven-compat:jar:3.6.0 -> No CQ so far, only 3.5.3 (all sub deps not covered so far)
* org.apache.maven:maven-core:jar:3.6.0 -> No CQ so far, only 3.5.3 (all sub deps not covered so far)
* org.apache.maven.shared:maven-dependency-tree:jar:3.0.1 -> No CQ so far, only 2.2 (all sub deps not covered so far)
* com.github.cliftonlabs:json-simple:jar:3.0.2 -> No CQ so far, only 1.1.1
* com.opencsv:opencsv:jar:4.4 -> No CQ so far, only 4.2
  * org.apache.commons:commons-text:jar:1.3 -> No CQ so far, only 1.2 and 1.4
  * commons-beanutils:commons-beanutils:jar:1.9.3 -> http://dev.eclipse.org/ipzilla/show_bug.cgi?id=19197
  * commons-collections:commons-collections:jar:3.2.2 -> CQ for 3.2.1 see above
  * org.apache.commons:commons-collections4:jar:4.2 -> No CQ so far, only 4.1
* org.apache.commons:commons-csv:jar:1.6 -> No CQ so far, only 1.5
* org.apache.maven.shared:maven-invoker:jar:3.0.1 -> No CQ so far, only 2.1.1

### To be handled
* org.jvnet.jaxb2_commons:jaxb2-basics-runtime:jar:1.11.1 -> No CQ so far
* org.gradle:gradle-core:jar:4.1 -> No CQ so far, are there newer versions, CQ exist for them?
* org.gradle:gradle-model-core:jar:4.1 -> No CQ so far, are there newer versions, CQ exist for them?
* org.gradle:gradle-base-services:jar:4.1 -> No CQ so far, are there newer versions, CQ exist for them?
* org.gradle:gradle-base-services-groovy:jar:4.1 -> No CQ so far, are there newer versions, CQ exist for them?
* org.gradle:gradle-logging:jar:4.1 -> No CQ so far, are there newer versions, CQ exist for them?
* org.kie:kie-api:jar:7.17.0.Final -> No CQ so far
  * org.kie.soup:kie-soup-maven-support:jar:7.17.0.Final -> No CQ so far
* org.kie:kie-internal:jar:7.17.0.Final -> No CQ so far
* org.drools:drools-compiler:jar:7.17.0.Final -> No CQ so far (all sub deps not covered so far)
* org.drools:drools-core:jar:7.17.0.Final -> No CQ so far (all sub deps not covered so far)
* org.spdx:spdx-tools:jar:2.1.15 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19212 (base CQ for 2.1.0 with special state, subs so far not handled)

## Test

### CQ opened for exact match
* junit:junit:jar:4.12 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19179
  * org.hamcrest:hamcrest-core:jar:1.3 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19180

### CQ opened for related version
* org.codehaus.plexus:plexus-utils:jar:3.1.1 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19189 (base CQ for 3.1.0)

### CQ not opened, related CQ exists
* org.mockito:mockito-core:jar:2.24.0 -> No CQ so far, only 2.23
  * net.bytebuddy:byte-buddy:jar:1.9.7 -> No CQ so far, only 1.9.0
  * net.bytebuddy:byte-buddy-agent:jar:1.9.7 -> No CQ so far, only 1.9.0
  * org.objenesis:objenesis:jar:2.6 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19190

### To be handled
* org.assertj:assertj-core:jar:3.11.1 -> CQ (von Max) not fully approved: https://dev.eclipse.org/ipzilla/show_bug.cgi?id=18519
* org.apache.maven.plugin-testing:maven-plugin-testing-harness:jar:3.3.0 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19193
  * org.codehaus.plexus:plexus-archiver:jar:2.2 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19194
    * org.codehaus.plexus:plexus-container-default:jar:1.0-alpha-9-stable-1 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19195 (base CQ for 1.0-beta-3.0.5 which is not approved, but how did approval for plexus-archiver work out?, there is another strange sub dependency)
    * org.codehaus.plexus:plexus-io:jar:2.0.4 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19196 (base CQ for 2.0.5)
* org.springframework:spring-test:jar:5.1.2.RELEASE -> No CQ so far, only 4.3.17
* org.glassfish:javax.json:jar:1.1.4 -> No CQ so far


