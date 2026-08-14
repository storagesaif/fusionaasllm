# Deploying on IBM Cloud ROKS (CPU-only, no GPU)

Tested config: 3 worker nodes, 24 vCPU / 120GB RAM each, OCP 4.20.

## 1. Install RHOAI (managed add-on required -- direct OLM subscription is blocked by IBM Cloud policy)

    ibmcloud ks cluster addon enable openshift-ai --cluster <cluster-name>
    ibmcloud ks cluster addon ls --cluster <cluster-name>   # wait for addon_deploy_success

## 2. Create DataScienceCluster

    oc apply -f docs/assets/dsc.yaml
    oc get pods -n redhat-ods-applications   # wait for all Running

KServe defaults to RawDeployment mode on ROKS (no Serverless/ServiceMesh operators needed) -- confirmed via:

    oc get dsc default-dsc -o jsonpath='{.spec.components.kserve.defaultDeploymentMode}'

## 3. Deploy the RAG stack with an ungated CPU model

Meta Llama models require gated repo approval (can take days) -- use granite-4-1-3b-cpu instead (ungated, Apache-2.0, IBM Granite).

    cd deploy/helm
    make install NAMESPACE=llama-stack-rag LLM=granite-4-1-3b-cpu DEVICE=cpu

## Known fix baked into rag-values.yaml.example

granite-4-1-3b-cpu pins VLLM_CPU_KVCACHE_SPACE=4 -- without this, vLLM auto-sizes KV cache to ~59GB regardless of container memory limit, causing OOMKill. Memory limit raised to 24Gi to accommodate.
