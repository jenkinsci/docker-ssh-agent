final String cronExpr = env.BRANCH_IS_PRIMARY ? '@daily' : ''

properties([
    buildDiscarder(logRotator(numToKeepStr: '10')),
    disableConcurrentBuilds(abortPrevious: true),
    pipelineTriggers([cron(cronExpr)]),
])

def allImagesTypeAndTheirVariants = [
    'alpine_jdk21':               ['linux', 'alpine', 'jdk21'],
    'alpine_jdk25':               ['linux', 'alpine', 'jdk25'],
    'debian_jdk21':               ['linux', 'debian', 'jdk21'],
    'debian_jdk25':               ['linux', 'debian', 'jdk25'],
    'nanoserver-ltsc2022':        ['windows', 'nanoserver', 'jdk21', 'jdk25'],
    'windowsservercore-ltsc2022': ['windows', 'windowsservercore', 'jdk21', 'jdk25'],
    'windowsservercore-ltsc2025': ['windows', 'windowsservercore', 'jdk21', 'jdk25'],
]

// Specify java release(s) to build for Windows images
def allWindowsJavaReleases = [21, 25]

// Set to a version via a replay to simulate a publication (won't push anything)
def simulateTagPublication = ''

// Container registry credentials not available on ci.jenkins.io
def withContainerRegistry = false

// Publication only when simulated or on trusted.ci.jenkins.io
def doPublish = (!simulateTagPublication.isEmpty())
if (infra.isTrustedCiController()) {
    doPublish = true
    withContainerRegistry = true
}

def tag = simulateTagPublication ?: env.TAG_NAME

def imageTypesToBuild = allImagesTypeAndTheirVariants.keySet().toList()
def windowsJavaReleases = allWindowsJavaReleases.collect()
if (env.CHANGE_ID) {
    def requestedVariants = []
    pullRequest.labels.each { label ->
        if (label.startsWith('variant-')) {
            requestedVariants << label.replace('variant-', '')
        }
    }
    if (requestedVariants) {
        echo "Building only selected variant(s): ${requestedVariants}"

        imageTypesToBuild = allImagesTypeAndTheirVariants.findAll { image, variants ->
            variants.any { it in requestedVariants }
        }.keySet().toList()

        // Special case for JDK variants and Windows Java releases
        if (requestedVariants.any { it ==~ /jdk\d+/ }) {
            windowsJavaReleases = []
            requestedVariants.findAll { it.contains('jdk') }.each {
                windowsJavaReleases += it.replace('jdk', '')
            }
            echo "Building only Windows Java release(s): ${windowsJavaReleases}"
        }
        echo "Images to build: ${imageTypesToBuild}"
    }
}

// Specify parallel stages
def builds = [failFast: false]
imageTypesToBuild.each { imageType ->
    def label = 'linux'
    if (imageType.startsWith('nanoserver') || imageType.startsWith('windowsserver')) {
        label = 'windows-2025'
    }
    builds[imageType] = {
        withEnv([
            "IMAGE_TYPE=${imageType}",
        ]) {
            nodeWithTimeout(label, withContainerRegistry) {
                stage('Checkout') {
                    checkout scm
                }

                stage('Build') {
                    if (isUnix()) {
                        sh 'make docker-init'
                        sh 'make build'
                    } else {
                        windowsJavaReleases.each { javaRelease ->
                            withEnv(["JAVA_RELEASE_OVERRIDE=${javaRelease}"]) {
                                powershell './build.ps1 build'
                            }
                        }
                        archiveArtifacts artifacts: 'build-windows_*.yaml', allowEmptyArchive: true
                    }
                }

                if (doPublish) {
                    echo 'Skipping tests on publication'
                } else {
                    stage('Test') {
                        if (isUnix()) {
                            sh 'make test'
                        } else {
                            windowsJavaReleases.each { javaRelease ->
                                withEnv(["JAVA_RELEASE_OVERRIDE=${javaRelease}"]) {
                                    powershell './build.ps1 test'
                                }
                            }
                        }
                        junit 'target/**/junit-results*.xml'
                    }

                    if (isUnix()) {
                        // If the tests are passing for Linux AMD64, then we can build all the CPU architectures
                        stage('Multi-Arch Build') {
                            sh 'make "multiarchbuild-${IMAGE_TYPE}"'
                        }
                    }
                }

                if (doPublish) {
                    stage('Publish') {
                        // Only publish when a tag triggered the build
                        if (!tag) {
                            echo 'No tag: no publication'
                            return
                        }
                        withEnv([
                            "ON_TAG=true",
                            "VERSION=${tag}",
                            "BAKE_TARGET=${imageType}",
                        ]) {
                            if (isUnix()) {
                                sh 'make publish'
                            } else {
                                windowsJavaReleases.each { javaRelease ->
                                    withEnv(["JAVA_RELEASE_OVERRIDE=${javaRelease}"]) {
                                        powershell './build.ps1 publish'
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
    }
}

// Execute parallel stages
parallel builds

void nodeWithTimeout(String label, boolean withContainerRegistry, def body) {
    int retryCounter = 0
    retry(count: 2, conditions: [agent(), nonresumable()]) {
        String resolvedAgentLabel = label

        resolvedAgentLabel = infra.getBuildAgentLabel([
            useContainerAgent: false,
            platform: label,
            spotRetryCounter: retryCounter
        ])

        retryCounter++
        node(resolvedAgentLabel) {
            timeout(time: 60, unit: 'MINUTES') {
                if (withContainerRegistry) {
                    infra.withContainerRegistry {
                        body.call()
                    }
                } else {
                    body.call()
                }
            }
        }
    }
}

// // vim: ft=groovy
