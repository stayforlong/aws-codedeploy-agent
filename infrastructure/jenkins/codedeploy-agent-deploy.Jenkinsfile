@Library('jenkins-shared-libraries') _

// Builds our fork of the AWS CodeDeploy agent (branch sfl-<version> of this repository) for x86_64 and aarch64 and
// uploads the binaries to the release bucket. Our ami-bakery replaces the binary of the official package with them.
// This file lives only in the sfl-release branch and the Jenkins job reads it from there, like krakend-ce-deploy.
// How to upgrade the fork: "Open source forks" page of the PLAT space in Confluence.

lock("codedeploy-agent-deploy") {
    datadog(tags: ["env:production"]) {
        node("build") {
            properties([
                    buildDiscarder(logRotator(daysToKeepStr: '30', numToKeepStr: '')),
                    parameters([
                            string(defaultValue: '', description: 'Commit or branch to build: the HEAD of the sfl-<version> branch', name: 'commit', trim: true)
                    ])
            ])

            def applicationVersion = resolveApplicationVersion()
            // Public image with zig and cargo-zigbuild (https://github.com/rust-cross/cargo-zigbuild), pinned by digest
            def builderImage = "ghcr.io/rust-cross/cargo-zigbuild:0.24.1@sha256:3abe26afb5537ea225c223c6790c1bf056271ef51ea52d2c4e343c569c8f129a"

            try {

                stage("Download source code") {
                    checkout([$class: 'GitSCM', branches: [[name: params.commit]],
                        userRemoteConfigs: [[url: "git@github.com:stayforlong/aws-codedeploy-agent.git"]]])
                }

                stage("Build binaries") {
                    // The image does not have the Rust toolchain that this repository pins in rust-toolchain.toml:
                    // rustup installs it (and the two targets) into /tmp, because the container runs with the user
                    // of the node and not as root. The .2.17 suffix pins the glibc floor of the binaries, as the
                    // official packages do, so they also run on Ubuntu 22.04.
                    sh("""
                        docker pull ${builderImage}
                        docker run --rm \
                            --volume \$PWD:/app \
                            --workdir /app \
                            --user \$(id -u):\$(id -g) \
                            -e HOME=/tmp \
                            -e CARGO_HOME=/tmp/cargo \
                            -e RUSTUP_HOME=/tmp/rustup \
                            -e CARGO_BUILD_JOBS=4 \
                            ${builderImage} \
                            bash -c "rustup set profile minimal && rustup target add x86_64-unknown-linux-gnu aarch64-unknown-linux-gnu && cargo zigbuild --release --target x86_64-unknown-linux-gnu.2.17 && cargo zigbuild --release --target aarch64-unknown-linux-gnu.2.17"
                    """)
                }

                stage("Upload binaries to S3") {
                    sh("""
                        agent_version=\$(grep -m 1 '^version' Cargo.toml | sed 's/^.*"\\(.*\\)"/\\1/')
                        sha256sum target/x86_64-unknown-linux-gnu/release/codedeploy-agent target/aarch64-unknown-linux-gnu/release/codedeploy-agent
                        aws --region=eu-west-1 s3 cp --storage-class STANDARD_IA --acl "public-read" target/x86_64-unknown-linux-gnu/release/codedeploy-agent s3://release.s4long.com/packages/codedeploy-agent/x86_64/codedeploy-agent-\$agent_version-${applicationVersion}
                        aws --region=eu-west-1 s3 cp --storage-class STANDARD_IA --acl "public-read" target/aarch64-unknown-linux-gnu/release/codedeploy-agent s3://release.s4long.com/packages/codedeploy-agent/aarch64/codedeploy-agent-\$agent_version-${applicationVersion}
                    """)
                }

            } finally {
                deleteDir()
            }
        }
    }
}
