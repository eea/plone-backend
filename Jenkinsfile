pipeline {
  agent any

  environment {
    IMAGE_NAME = "eeacms/plone-backend"
    GIT_NAME = "plone-backend"
  }

  parameters {
    string(defaultValue: '', description: 'Run tests with GIT_BRANCH env enabled', name: 'TARGET_BRANCH')
  }
  
  stages {
    stage('Build & Test & Push') {
      environment {
        // Unique per build (job + branch + build number), so concurrent builds never share an image name
        TAG = BUILD_TAG.toLowerCase()
      }
      steps {
        node(label: 'docker') {
          script {
            // Final tag: git tag on tag builds, 'latest' on master, nothing to push otherwise
            def pushTag = ''
            if (env.TAG_NAME) {
              pushTag = env.TAG_NAME
            } else if (env.BRANCH_NAME == 'master') {
              pushTag = 'latest'
            }
            env.PUSH_TAG = pushTag
            checkout scm
            // Everything runs inside withRegistry: buildx keeps builders in DOCKER_CONFIG,
            // which withRegistry may point to a temporary directory.
            docker.withRegistry('', 'eeajenkins') {
              try {
                // A new, empty builder per build: no stale cache (fresh dependencies, like
                // --no-cache) and no clash with concurrent builds on the node.
                sh '''
                  docker buildx create --name ${TAG} --driver docker-container
                  docker buildx build --builder ${TAG} --pull \
                    --platform linux/amd64 \
                    -t ${IMAGE_NAME}:${TAG} --load .
                '''
                // Fails the stage (and skips the push below) if tests fail
                sh '''./test/run.sh ${IMAGE_NAME}:${TAG}'''
                if (pushTag) {
                  // Same builder: amd64 comes from its cache, so the pushed amd64 image is
                  // the tested one; only arm64 is built here. One multi-arch tag.
                  sh '''
                    ls /proc/sys/fs/binfmt_misc/qemu-aarch64 2>/dev/null || docker run --privileged --rm tonistiigi/binfmt --install arm64
                    docker buildx build --builder ${TAG} \
                      --platform linux/amd64,linux/arm64 \
                      -t ${IMAGE_NAME}:${PUSH_TAG} --push .
                  '''
                }
              } finally {
                sh script: "docker buildx rm ${TAG}", returnStatus: true
                sh script: "docker rmi ${IMAGE_NAME}:${TAG}", returnStatus: true
              }
            }
          }
        }
      }
    }
 
    stage('Release on tag creation') {
      when {
        buildingTag()
      }
      steps{
        node(label: 'docker') {
          withCredentials([string(credentialsId: 'eea-jenkins-token', variable: 'GITHUB_TOKEN'),  string(credentialsId: 'plone-backend-trigger', variable: 'TRIGGER_MAIN_URL'), usernamePassword(credentialsId: 'jekinsdockerhub', usernameVariable: 'DOCKERHUB_USER', passwordVariable: 'DOCKERHUB_PASS')]) {
           sh '''docker pull eeacms/gitflow; docker run -i --rm --name="$BUILD_TAG"  -e GIT_BRANCH="$BRANCH_NAME" -e GIT_NAME="$GIT_NAME" -e DOCKERHUB_REPO="eeacms/plone-backend" -e GIT_TOKEN="$GITHUB_TOKEN" -e DOCKERHUB_USER="$DOCKERHUB_USER" -e DOCKERHUB_PASS="$DOCKERHUB_PASS"  -e TRIGGER_MAIN_URL="$TRIGGER_MAIN_URL" -e DEPENDENT_DOCKERFILE_URL="eea/eea-website-backend/blob/master/Dockerfile eea/fise-backend/blob/master/Dockerfile eea/advisory-board-backend/blob/master/Dockerfile eea/bise-backend/blob/plone-6/Dockerfile" -e GITFLOW_BEHAVIOR="RUN_ON_TAG" eeacms/gitflow'''
         }

        }
      }
    }


 }

  post { 
    always {
      cleanWs(cleanWhenAborted: true, cleanWhenFailure: true, cleanWhenNotBuilt: true, cleanWhenSuccess: true, cleanWhenUnstable: true, deleteDirs: true)
    }
    changed {
      script {
        def details = """<h1>${env.JOB_NAME} - Build #${env.BUILD_NUMBER} - ${currentBuild.currentResult}</h1>
                         <p>Check console output at <a href="${env.BUILD_URL}/display/redirect">${env.JOB_BASE_NAME} - #${env.BUILD_NUMBER}</a></p>
                      """
        emailext(
        subject: '$DEFAULT_SUBJECT',
        body: details,
        attachLog: true,
        compressLog: true,
        recipientProviders: [[$class: 'DevelopersRecipientProvider'], [$class: 'CulpritsRecipientProvider']]
        )
      }
    }
  }
}
