pipeline {
    agent any

    stages {
        stage('Show disk usage') {
            steps {
                sh '''
                    echo "===== CURRENT DISK STATE ====="
                    echo "Host:"
                    hostname

                    echo ""
                    echo "Date:"
                    date

                    echo ""
                    echo "Disk partitions, size, used and available space:"
                    df -hT

                    echo ""
                    echo "Block devices:"
                    lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
                '''
            }
        }

        stage('Show process with max memory usage') {
            steps {
                sh '''
                    echo "===== PROCESS WITH MAX MEMORY USAGE ====="

                    echo "Top process by RSS memory:"
                    ps -eo pid,comm,%mem,rss,vsz --sort=-rss | head -n 2

                    echo ""
                    echo "Process name with the highest memory usage:"
                    ps -eo comm= --sort=-rss | head -n 1
                '''
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution finished.'
        }
    }
}
