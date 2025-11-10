* CISAが公開している
* APIはないがjsonがある
* curl -s https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json | jq '.'
* 定期的に更新されるのでdataAddedを見る。ただしCISAに登録された日なので注意