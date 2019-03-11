# Identified dependencies and the corresponding CQ at Eclipse Foundation

## Compile
* org.jvnet.jaxb2_commons:jaxb2-basics-runtime:jar:1.11.1 -> Kein CQ bisher
* org.slf4j:slf4j-api:jar:1.7.25 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19177
* org.apache.commons:commons-lang3:jar:3.8.1 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19178

## Test
* junit:junit:jar:4.12 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19179
* org.hamcrest:hamcrest-core:jar:1.3 -> https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19180
* org.assertj:assertj-core:jar:3.11.1 -> CQ (von Max) not fully approved: https://dev.eclipse.org/ipzilla/show_bug.cgi?id=18519