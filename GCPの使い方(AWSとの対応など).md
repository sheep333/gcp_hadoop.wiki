# Compute Engine(EC2)

# VPC network(VPN)

# GCS(AmazonS3)

# BigTable(≒DynamoDB)
- DynamoDBと違ってデータの大きさ制限とかないかも？？

# BigData(Redshift)

# DataProc(MapReduce)
- cluster-m(master)
- cluster-n(node)
- hadoopで`hadoop fs -ls gs://${BUCKET}`とかでHDFSの代わりにGCSのファイルを直接参照することが可能
- spark-submitでjobを実行させることが可能(レッスンではSSHでマスターノードにログインし、pythonコードを作成してjobを実行したが、ファイルGCP上にもjobというカテゴリがあるのでこちらに登録しておくのも管理しやすそうだしありかも。)
- BigQueryはQueryにかけてからHadoopに読み込ませるべし