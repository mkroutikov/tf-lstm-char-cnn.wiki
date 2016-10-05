Running this project in google cloud requires some modifications (to be implemented in master):

1. put code in a separate python module
2. change IO to use TensorFlow file io (which transparently supports google storage urls)

```
JOB_NAME=cnn1

PROJECT_ID=`gcloud config list project --format "value(core.project)"`
TRAIN_BUCKET=gs://${PROJECT_ID}-ml
TRAIN_PATH=${TRAIN_BUCKET}/${JOB_NAME}
gsutil rm -rf ${TRAIN_PATH}

cd tf-lstm-char-cnn
gsutil cp -r data ${TRAIN_PATH}/data
gsutil cp README.md  ${TRAIN_PATH}/train/

gcloud beta ml jobs submit training ${JOB_NAME} \
  --package-path=innod \
  --module-name=innod.train \
  --staging-bucket="${TRAIN_BUCKET}" \
  --region=us-central1 \
  -- \
  --data_dir="${TRAIN_PATH}/data" \
  --train_dir="${TRAIN_PATH}/train"

gcloud beta ml jobs describe --project ${PROJECT_ID} ${JOB_NAME}
```
