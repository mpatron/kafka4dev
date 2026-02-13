# Installation de Kafka sur 3 VM

~~~bash
sudo dnf --assumeyes --quiet --best update && sudo dnf --assumeyes --quiet autoremove
sudo dnf install -yqq java-21-openjdk-headless

sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
export SCALA_VERSION="2.13"
export KAFKA_VERSION="4.1.0"
export VERSION=${SCALA_VERSION}-${KAFKA_VERSION}
sudo groupadd --system kafka
sudo useradd -s /sbin/nologin --system -g kafka kafka
curl -sSL https://downloads.apache.org/kafka/${KAFKA_VERSION}/kafka_${VERSION}.tgz -o /tmp/kafka_${VERSION}.tgz
sudo mkdir -p /opt/kafka
sudo chown -R kafka:kafka /opt/kafka
sudo tar xvfz /tmp/kafka_${VERSION}.tgz -C /opt
sudo chown -R kafka:kafka /opt/kafka_${VERSION}
sudo ln -s /opt/kafka_${VERSION} /opt/kafka

~~~

~~~bash
cd /opt/kafka
alias genpasswdd="LC_ALL=C tr -dc '[:alnum:]' </dev/urandom | head -c 20; echo"
export KAFKA_CLUSTER_ID=$(genpasswdd)
sudo -u kafka bash -c '/opt/kafka/bin/kafka-storage.sh format --standalone -t vS2Wtl9Yfc3tQ3EQhLvl -c config/myserver.properties'

~~~

~~~bash
sudo vi /etc/systemd/system/kafka.service
sudo vi /opt/kafka/config/myserver.properties
grep -v '#' /opt/kafka/config/myserver.properties  | grep -v '^$'
sudo chown -R kafka:kafka /opt/kafka

sudo systemctl daemon-reload
sudo systemctl start kafka
sudo systemctl enable kafka
sudo journalctl -fu kafka.service
sudo systemctl status kafka

cd /opt/kafka
echo "plugin.path=libs/connect-file-4.1.0.jar" >> config/connect-standalone.properties

sudo -u kafka bash -c "/opt/kafka/bin/kafka-topics.sh --create --topic quickstart-events --bootstrap-server $(hostname -I | cut -f1 -d' '):9092"
sudo -u kafka bash -c "/opt/kafka/bin/kafka-topics.sh --describe --topic quickstart-events --bootstrap-server $(hostname -I | cut -f1 -d' '):9092"


sudo -u kafka bash -c "/opt/kafka/bin/kafka-console-producer.sh --topic quickstart-events --bootstrap-server $(hostname -I | cut -f1 -d' '):9092"
sudo -u kafka bash -c "/opt/kafka/bin/kafka-console-consumer.sh --topic quickstart-events --from-beginning --bootstrap-server localhost:9092"
~~~
