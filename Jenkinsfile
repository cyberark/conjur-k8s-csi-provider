#!/usr/bin/env groovy

@Library(['product-pipelines-shared-library', 'conjur-enterprise-sharedlib']) _

def productName = 'Conjur Kubernetes CSI Provider'
def productTypeName = 'Conjur Enterprise'

// Automated release, promotion and dependencies
properties([
  // Include the automated release parameters for the build
  release.addParams(),
  // Dependencies of the project that should trigger builds
  dependencies([
    'conjur-enterprise/conjur-authn-k8s-client',
    'conjur-enterprise/conjur-api-go'
  ])
])

// Performs release promotion.  No other stages will be run
if (params.MODE == "PROMOTE") {
  release.promote(params.VERSION_TO_PROMOTE) { infrapool, sourceVersion, targetVersion, assetDirectory ->
    // Any assets from sourceVersion Github release are available in assetDirectory
    // Any version number updates from sourceVersion to targetVersion occur here
    // Any publishing of targetVersion artifacts occur here
    // Anything added to assetDirectory will be attached to the Github Release

    env.INFRAPOOL_PRODUCT_NAME = "${productName}"
    env.INFRAPOOL_DD_PRODUCT_TYPE_NAME = "${productTypeName}"

    // Scan the images before promoting
    def scans = [:]

    scans["Scan main Docker image"] = {
      runSecurityScans(
        image: "registry.tld/conjur-k8s-csi-provider:${sourceVersion}",
        buildMode: params.MODE,
        branch: env.BRANCH_NAME,
        arch: 'linux/amd64')
    }

    scans["Scan RedHat Docker image"] = {
      runSecurityScans(
            image: "registry.tld/conjur-k8s-csi-provider-redhat:${sourceVersion}",
            buildMode: params.MODE,
            branch: env.BRANCH_NAME,
            arch: 'linux/amd64')
    }

    parallel scans

    // Pull existing images from internal registry in order to promote
    infrapool.agentSh """
      export PATH="release-tools/bin:${PATH}"
      docker pull registry.tld/conjur-k8s-csi-provider:${sourceVersion}
      docker pull registry.tld/conjur-k8s-csi-provider-redhat:${sourceVersion}
      # Promote source version to target version.
      summon --environment release bin/publish --promote --source ${sourceVersion} --target ${targetVersion}
    """

    // Save the image as a tar.gz, sign it, then attach the signed artifacts
    // to assetDirectory so they're included in the Github release
    def dockerImage = "conjur-k8s-csi-provider-img-${targetVersion}.tar.gz"
    infrapool.agentSh "docker save cyberark/conjur-k8s-csi-provider:${targetVersion} | gzip > ${dockerImage}"
    infrapool.agentGet from: "${dockerImage}", to: "./"
    signArtifacts patterns: ["${dockerImage}"]
    infrapool.agentPut from: "${dockerImage}*", to: "${assetDirectory}"

    // Ensure the working directory is a safe git directory for the subsequent
    // promotion operations after this block.
    sh 'git config --global --add safe.directory "$(pwd)"'
  }

  release.copyEnterpriseRelease(params.VERSION_TO_PROMOTE)
  return
}

pipeline {
  agent { label 'conjur-enterprise-AmznDocker' }

  options {
    timestamps()
    buildDiscarder(logRotator(numToKeepStr: '30'))
  }

  environment {
    // Sets the MODE to the specified or autocalculated value as appropriate
    MODE = release.canonicalizeMode()

    // Values to direct scan results to the right place in DefectDojo
    INFRAPOOL_PRODUCT_NAME = "${productName}"
    INFRAPOOL_DD_PRODUCT_TYPE_NAME = "${productTypeName}"
  }

  triggers {
    parameterizedCron("""
      ${getDailyCronString("%NIGHTLY=true")}
      ${getWeeklyCronString("H(1-5)", "%MODE=RELEASE")}
    """)
  }

  parameters {
    booleanParam(name: 'NIGHTLY', defaultValue: false, description: 'Run CSI Provider tests against all supported platforms: Kubernetes, Openshift Current/Oldest')
    booleanParam(name: 'TEST_OCP_NEXT', defaultValue: false, description: 'Run CSI Provider tests against next Openshift version')
  }

  stages {
    // Aborts any builds triggered by another project that wouldn't include any changes
    stage ("Skip build if triggering job didn't create a release") {
      when {
        expression {
          MODE == "SKIP"
        }
      }
      steps {
        script {
          currentBuild.result = 'ABORTED'
          error("Aborting build because this build was triggered from upstream, but no release was built")
        }
      }
    }

    stage('Scan for internal URLs') {
      steps {
        script {
          detectInternalUrls()
        }
      }
    }

    stage('Mark Workspace as Safe Git Directory') {
      steps {
        script {
          sh "git config --global --add safe.directory $WORKSPACE"
        }
      }
    }

    // Generates a VERSION file based on the current build number and latest version in CHANGELOG.md
    stage('Validate Changelog and set version') {
      steps {
        script {
          updateVersion("CHANGELOG.md", "${BUILD_NUMBER}")
        }
      }
    }

    stage('Get latest upstream dependencies') {
      steps {
        script {
          updatePrivateGoDependencies("${WORKSPACE}/go.mod")
        }
      }
    }

    stage('Build Docker image') {
      steps {
        script {
          sh 'bin/build'
        }
      }
    }

    // Required for scanning the images.
    stage('Push images to internal registry') {
      steps {
        script {
          sh './bin/publish --internal'
        }
      }
    }

    stage('Scan Docker Image') {
      parallel {
        stage("Scan main Docker Image") {
          steps {
            script {
              VERSION = sh(returnStdout: true, script: 'cat VERSION').trim()
              runSecurityScans(
                image: "registry.tld/conjur-k8s-csi-provider:${VERSION}",
                buildMode: params.MODE,
                branch: env.BRANCH_NAME,
                arch: 'linux/amd64')
            }
          }
        }
        stage("Scan RedHat Docker image") {
          steps {
            script {
              VERSION = sh(returnStdout: true, script: 'cat VERSION').trim()
              runSecurityScans(
                image: "registry.tld/conjur-k8s-csi-provider-redhat:${VERSION}",
                buildMode: params.MODE,
                branch: env.BRANCH_NAME,
                arch: 'linux/amd64')
            }
          }
        }
      }
    }

    stage('Helm tests'){
      parallel {
        stage('Helm unittest') {
          steps { script { sh 'bin/test_helm_unit' } }
        }
        stage('Helm lint') {
          steps { script { sh 'bin/test_helm_schema' } }
        }
      }
    }

    stage('Validate log messages') {
      steps { validateLogMessages() }
    }

    stage('Unit tests'){
      steps {
        script {
          sh 'bin/test_unit'
          stash name: 'xml-out', includes: 'output/*.xml'
        }
      }
      post {
        always {
          script {
            unstash 'xml-out'
            junit 'output/junit.xml'

            recordCoverage(
              tools: [[parser: 'COBERTURA', pattern: 'output/coverage.xml']],
              sourceCodeEncoding: 'ASCII',
              skipPublishingChecks: false,
              qualityGates: [
                [threshold: 70.0, metric: 'LINE',   baseline: 'PROJECT', criticality: 'UNSTABLE'],
                [threshold: 70.0, metric: 'BRANCH', baseline: 'PROJECT', criticality: 'NOTE'],
                [threshold: 70.0, metric: 'METHOD', baseline: 'PROJECT', criticality: 'NOTE']
              ]
            )

            codacy action: 'reportCoverage', filePath: "output/coverage.xml"
          }
        }
      }
    }

    stage ("E2E Test") {
      steps {
        script {
          sh 'bin/test_e2e'
        }
      }
    }

    stage("E2E Test (Openshift - Current)") {
      when {
        expression { params.NIGHTLY }
      }
      steps {
        script { sh 'bin/test_e2e openshift current' }
      }
    }

    stage("E2E Test (Openshift - Oldest)") {
      when {
        expression { params.NIGHTLY }
      }
      steps {
        script { sh 'bin/test_e2e openshift oldest' }
      }
    }

    stage("E2E Test (Openshift - Next)") {
      when {
        expression { params.TEST_OCP_NEXT }
      }
      steps {
        script { sh 'bin/test_e2e openshift next' }
      }
    }

    stage('Package artifacts') {
      when {
        expression {
          MODE == "RELEASE"
        }
      }
      steps {
        script {
          sh 'bin/package_helm'
        }
      }
    }

    stage('Release') {
      when {
        expression {
          MODE == "RELEASE"
        }
      }
      steps {
        script {
          release { billOfMaterialsDirectory, assetDirectory, toolsDirectory ->
            // Publish release artifacts to all the appropriate locations

            // Copy any artifacts to assetDirectory to attach them to the Github release
            sh "cp -r helm-artifacts/*.tgz ${assetDirectory}"

            // Create Go application SBOM using the go.mod version for the golang container image
            sh """export PATH="${toolsDirectory}/bin:${PATH}" && go-bom --tools "${toolsDirectory}" --go-mod ./go.mod --image "golang" --main "cmd/conjur-k8s-csi-provider/" --output "${billOfMaterialsDirectory}/go-app-bom.json" """
            // Create Go module SBOM
            sh """export PATH="${toolsDirectory}/bin:${PATH}" && go-bom --tools "${toolsDirectory}" --go-mod ./go.mod --image "golang" --output "${billOfMaterialsDirectory}/go-mod-bom.json" """
            sh 'bin/publish --edge'
          }
        }
      }
    }
  }
  post {
    always {
      releasePoolResources()
    }
  }
}
