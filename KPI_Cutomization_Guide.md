# Complete KPI Replacement Guide

## Overview

This guide provides exact file locations and line numbers for completely replacing the existing KPIs with new ones. We'll use latency and throughput as example new KPIs to replace the current bitrate_DL/UL, snr, and retx KPIs.

## Step 1: Update Configuration File

File: config.yaml  
Lines to modify: 30, 34, 38, 42, 46

```yaml
# BEFORE (Current KPIs)
p0_nominal_WA_weights: [0.6, 0.4] # weights assigned to average value of DL bitrate and SNR
dl_carrierBandwidth_WA_weights: [0.6, 0.4] # weights assigned to average value of DL bitrate and SNR
ul_carrierBandwidth_WA_weights: [0.6, -0.4] # weights assigned to average value of UL bitrate and SNR
att_tx_WA_weights: [0.6, 0.4] # weights assigned to average value of DL bitrate and SNR
att_rx_WA_weights: [0.6, -0.4] # weights assigned to average value of UL bitrate and number of retransmissions requested by the UE (retx)

# AFTER (New KPIs: latency and throughput)
p0_nominal_WA_weights: [0.7, 0.3] # weights assigned to average value of throughput and latency
dl_carrierBandwidth_WA_weights: [0.7, 0.3] # weights assigned to average value of throughput and latency
ul_carrierBandwidth_WA_weights: [0.7, 0.3] # weights assigned to average value of throughput and latency
att_tx_WA_weights: [0.7, 0.3] # weights assigned to average value of throughput and latency
att_rx_WA_weights: [0.7, 0.3] # weights assigned to average value of throughput and latency
```

## Step 2: Update Database Schemas

File: agentic_llm_workflow/utils.py  
Lines to modify: 512-528

```python
# BEFORE (Current schema)
cursor.execute(f"""
    CREATE TABLE IF NOT EXISTS {table_name} (
        Parameter TEXT,
        Value INT,
        name TEXT,
        mcs_DL FLOAT,
        retx FLOAT,
        txo FLOAT,
        bitrate_DL FLOAT,
        snr FLOAT,
        mcs_UL FLOAT,
        rxko_gNB FLOAT,
        rxok FLOAT,
        bitrate_UL FLOAT,
        LDPC_iterations FLOAT
    )
""")

# AFTER (New schema with latency and throughput)
cursor.execute(f"""
    CREATE TABLE IF NOT EXISTS {table_name} (
        Parameter TEXT,
        Value INT,
        name TEXT,
        throughput FLOAT,
        latency FLOAT,
        mcs_DL FLOAT,
        txo FLOAT,
        mcs_UL FLOAT,
        rxko_gNB FLOAT,
        rxok FLOAT,
        LDPC_iterations FLOAT
    )
""")
```

Lines to modify: 554-558 (INSERT statement)

```python
# BEFORE
cursor.execute(f"""
    INSERT INTO {table_name} (
        Parameter, Value, name, mcs_DL, retx, txo,
        bitrate_DL, snr, mcs_UL, rxko_gNB, rxok, bitrate_UL, LDPC_iterations
    ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
""", (
    row["Parameter"],
    value,
    row["name"],
    row["mcs ( in DL)"],
    float(row["retx (# of retransmissions requested by the UE)"]),
    float(row["txok (# of successful transmissions)"]),
    float(row['bit rate (average bitrate (at the MAC layer), in bits per second in DL)']),
    float(row["snr"]),
    row["mcs (UL)"],
    float(row["rxko (# of retransmissions requested by the gNB)"]),
    float(row["rxok (# of received uplink transport blocks without error)"]),
    float(row["bitrate UL(mbps)"]),
    row["# of iterations of the†LDPC decoder"]
))

# AFTER
cursor.execute(f"""
    INSERT INTO {table_name} (
        Parameter, Value, name, throughput, latency, mcs_DL, txo,
        mcs_UL, rxko_gNB, rxok, LDPC_iterations
    ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
""", (
    row["Parameter"],
    value,
    row["name"],
    float(row["throughput"]),  # New KPI
    float(row["latency"]),     # New KPI
    row["mcs ( in DL)"],
    float(row["txok (# of successful transmissions)"]),
    row["mcs (UL)"],
    float(row["rxko (# of retransmissions requested by the gNB)"]),
    float(row["rxok (# of received uplink transport blocks without error)"]),
    row["# of iterations of the†LDPC decoder"]
))
```

## Step 3: Update Agent SQL Queries

File: agentic_llm_workflow/agents.py

### Monitoring Agent - p0_nominal

Lines to modify: 155-161

```python
# BEFORE
prompt = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{config['table_name']}" with columns "tstamp", "pusch_snr", "p0_nominal", "dl_aggr_tbs".
    Write the SQL query which does the following:
    1. Makes another new column called "bitrate_dl", such that bitrate_dl[i] = max(0, (1000* (dl_aggr_tbs[i]-dl_aggr_tbs[i-1]))/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "snr", such that snr[i] = pusch_snr[i]
    3. Finds the average of "bitrate_dl" and "snr" ,for these values of "p0_nominal" : {p0_nominal_current}
    The SQL query should return me these columns in this order: "p0_nominal","Average_of_bitrate_dl", "Average_of_snr". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''

# AFTER
prompt = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{config['table_name']}" with columns "tstamp", "rtt_latency", "p0_nominal", "throughput_bytes".
    Write the SQL query which does the following:
    1. Makes another new column called "throughput", such that throughput[i] = max(0, (throughput_bytes[i]-throughput_bytes[i-1])/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "latency", such that latency[i] = rtt_latency[i]
    3. Finds the average of "throughput" and "latency" ,for these values of "p0_nominal" : {p0_nominal_current}
    The SQL query should return me these columns in this order: "p0_nominal","Average_of_throughput", "Average_of_latency". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''
```

### Monitoring Agent - dl_carrierBandwidth

Lines to modify: 210-216

```python
# BEFORE
prompt = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{config['table_name']}" with columns "tstamp", "pusch_snr", "dl_carrierBandwidth", "dl_aggr_tbs".
    Write the SQL query which does the following:
    1. Makes another new column called "bitrate_dl", such that bitrate_dl[i] = max(0, (1000* (dl_aggr_tbs[i]-dl_aggr_tbs[i-1]))/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "snr", such that snr[i] = pusch_snr[i]
    3. Finds the average of "bitrate_dl" and "snr" ,for these values of "dl_carrierBandwidth" : {dl_carrierBandwidth_current}
    The SQL query should return me these columns in this order: "dl_carrierBandwidth","Average_of_bitrate_dl", "Average_of_snr". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''

# AFTER
prompt = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{config['table_name']}" with columns "tstamp", "rtt_latency", "dl_carrierBandwidth", "throughput_bytes".
    Write the SQL query which does the following:
    1. Makes another new column called "throughput", such that throughput[i] = max(0, (throughput_bytes[i]-throughput_bytes[i-1])/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "latency", such that latency[i] = rtt_latency[i]
    3. Finds the average of "throughput" and "latency" ,for these values of "dl_carrierBandwidth" : {dl_carrierBandwidth_current}
    The SQL query should return me these columns in this order: "dl_carrierBandwidth","Average_of_throughput", "Average_of_latency". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''
```

### Monitoring Agent - ul_carrierBandwidth

Lines to modify: 266-272

```python
# BEFORE
prompt = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{config['table_name']}" with columns "tstamp", "dl_harq_round1", "dl_harq_round2", "dl_harq_round3", "ul_carrierBandwidth", "ul_aggr_tbs".
    Write the SQL query which does the following:
    1. Makes another new column called "bitrate_ul", such that bitrate_ul[i] = max(0, (1000* (ul_aggr_tbs[i]-ul_aggr_tbs[i-1]))/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "retx", such that retx[i] = max(0, (1000*(dl_harq_round0[i] + dl_harq_round1[i] + dl_harq_round2[i] + dl_harq_round3[i] - dl_harq_round0[i-1] - dl_harq_round1[i-1] - dl_harq_round2[i-1] - dl_harq_round3[i-1] ))/ (tstamp[i]-tstamp[i-1]))
    3. Finds the average of "bitrate_ul" and "retx" ,for these values of "ul_carrierBandwidth" : {ul_carrierBandwidth_current}
    The SQL query should return me these columns in this order: "ul_carrierBandwidth","Average_of_bitrate_ul", "Average_of_retx". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''

# AFTER
prompt = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{config['table_name']}" with columns "tstamp", "rtt_latency", "ul_carrierBandwidth", "throughput_bytes".
    Write the SQL query which does the following:
    1. Makes another new column called "throughput", such that throughput[i] = max(0, (throughput_bytes[i]-throughput_bytes[i-1])/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "latency", such that latency[i] = rtt_latency[i]
    3. Finds the average of "throughput" and "latency" ,for these values of "ul_carrierBandwidth" : {ul_carrierBandwidth_current}
    The SQL query should return me these columns in this order: "ul_carrierBandwidth","Average_of_throughput", "Average_of_latency". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''
```

### Monitoring Agent - att_tx

Lines to modify: 321-327

```python
# BEFORE
prompt = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{config['table_name']}" with columns "tstamp", "pusch_snr", "att_tx", "dl_aggr_tbs".
    Write the SQL query which does the following:
    1. Makes another new column called "bitrate_dl", such that bitrate_dl[i] = max(0, (1000* (dl_aggr_tbs[i]-dl_aggr_tbs[i-1]))/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "snr", such that snr[i] = pusch_snr[i]
    3. Finds the average of "bitrate_dl" and "snr" ,for these values of "att_tx" : {att_tx_current}
    The SQL query should return me these columns in this order: "att_tx","Average_of_bitrate_dl", "Average_of_snr". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''

# AFTER
prompt = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{config['table_name']}" with columns "tstamp", "rtt_latency", "att_tx", "throughput_bytes".
    Write the SQL query which does the following:
    1. Makes another new column called "throughput", such that throughput[i] = max(0, (throughput_bytes[i]-throughput_bytes[i-1])/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "latency", such that latency[i] = rtt_latency[i]
    3. Finds the average of "throughput" and "latency" ,for these values of "att_tx" : {att_tx_current}
    The SQL query should return me these columns in this order: "att_tx","Average_of_throughput", "Average_of_latency". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''
```

### Monitoring Agent - att_rx

Lines to modify: 376-382

```python
# BEFORE
prompt = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{config['table_name']}" with columns "tstamp", "dl_harq_round1", "dl_harq_round2", "dl_harq_round3", "att_rx", "ul_aggr_tbs".
    Write the SQL query which does the following:
    1. Makes another new column called "bitrate_ul", such that bitrate_ul[i] = max(0, (1000* (ul_aggr_tbs[i]-ul_aggr_tbs[i-1]))/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "retx", such that retx[i] = max(0, (1000*(dl_harq_round0[i] + dl_harq_round1[i] + dl_harq_round2[i] + dl_harq_round3[i] - dl_harq_round0[i-1] - dl_harq_round1[i-1] - dl_harq_round2[i-1] - dl_harq_round3[i-1] ))/ (tstamp[i]-tstamp[i-1]))
    3. Finds the average of "bitrate_ul" and "retx" ,for these values of "att_rx" : {att_rx_current}
    The SQL query should return me these columns in this order: "att_rx","Average_of_bitrate_ul", "Average_of_retx". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''

# AFTER
prompt = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{config['table_name']}" with columns "tstamp", "rtt_latency", "att_rx", "throughput_bytes".
    Write the SQL query which does the following:
    1. Makes another new column called "throughput", such that throughput[i] = max(0, (throughput_bytes[i]-throughput_bytes[i-1])/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "latency", such that latency[i] = rtt_latency[i]
    3. Finds the average of "throughput" and "latency" ,for these values of "att_rx" : {att_rx_current}
    The SQL query should return me these columns in this order: "att_rx","Average_of_throughput", "Average_of_latency". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''
```

### Configuration Agent - Historical Data Query

Lines to modify: 523-530

```python
# BEFORE
prompt2 = f''' Your task is to create a SQL query, execute it using the execute_historical_sql tool to get the proper result dataframe, and return the resulting answer dataframe. \
    If you get error, make another call with proper SQL to the tool to get proper answer.
    There is a table called "kpis" with columns "Parameter", "Value", "snr", "bitrate_DL". \
    Write an SQL query which does the following:
        1. Filter rows where "Parameter" value is "P0 Nominal".
        2. Find average of "bitrate_DL" and "snr", FOR EACH of these distinct "Value" separately: {config['p0_nominal_values']}.  
    The SQL query should return me these columns in the given order: "p0_nominal", "Average_of_bitrate_DL", "Average_of_snr". 
    Also add filter to remove the rows where "snr" and "bitrate_DL" values are 0. \
    You should only print the dataframe, with column names, received from the execute_historical_sql tool in following format: "data_frame : ,explanation: "
    If your first call gets error, make sure to rerun with full SQL again to get proper response from the SQL Query.'''

# AFTER
prompt2 = f''' Your task is to create a SQL query, execute it using the execute_historical_sql tool to get the proper result dataframe, and return the resulting answer dataframe. \
    If you get error, make another call with proper SQL to the tool to get proper answer.
    There is a table called "kpis" with columns "Parameter", "Value", "throughput", "latency". \
    Write an SQL query which does the following:
        1. Filter rows where "Parameter" value is "P0 Nominal".
        2. Find average of "throughput" and "latency", FOR EACH of these distinct "Value" separately: {config['p0_nominal_values']}.  
    The SQL query should return me these columns in the given order: "p0_nominal", "Average_of_throughput", "Average_of_latency". 
    Also add filter to remove the rows where "throughput" and "latency" values are 0. \
    You should only print the dataframe, with column names, received from the execute_historical_sql tool in following format: "data_frame : ,explanation: "
    If your first call gets error, make sure to rerun with full SQL again to get proper response from the SQL Query.'''
```

### Validation Agent - p0_nominal

Lines to modify: 1176-1182

```python
# BEFORE
prompt2 = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{yaml.safe_load(open('config.yaml', 'r'))['table_name']}" with columns "tstamp", "pusch_snr", "p0_nominal", "dl_aggr_tbs".
    Write the SQL query which does the following:
    1. Makes another new column called "bitrate_dl", such that bitrate_dl[i] = max(0, (1000* (dl_aggr_tbs[i]-dl_aggr_tbs[i-1]))/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "snr", such that snr[i] = pusch_snr[i]
    3. Finds the average of "bitrate_dl" and "snr" ,for these values of "p0_nominal" : {state["vars_new"]["p0_nominal"]}, {state["vars_current"]["p0_nominal"]}
    The SQL query should return me these columns in this order: "p0_nominal","Average_of_bitrate_dl", "Average_of_snr". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''

# AFTER
prompt2 = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{yaml.safe_load(open('config.yaml', 'r'))['table_name']}" with columns "tstamp", "rtt_latency", "p0_nominal", "throughput_bytes".
    Write the SQL query which does the following:
    1. Makes another new column called "throughput", such that throughput[i] = max(0, (throughput_bytes[i]-throughput_bytes[i-1])/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "latency", such that latency[i] = rtt_latency[i]
    3. Finds the average of "throughput" and "latency" ,for these values of "p0_nominal" : {state["vars_new"]["p0_nominal"]}, {state["vars_current"]["p0_nominal"]}
    The SQL query should return me these columns in this order: "p0_nominal","Average_of_throughput", "Average_of_latency". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''
```

### Validation Agent - dl_carrierBandwidth

Lines to modify: 1273-1279

```python
# BEFORE
prompt2 = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{yaml.safe_load(open('config.yaml', 'r'))['table_name']}" with columns "tstamp", "pusch_snr", "dl_carrierBandwidth", "dl_aggr_tbs".
    Write the SQL query which does the following:
    1. Makes another new column called "bitrate_dl", such that bitrate_dl[i] = max(0, (1000* (dl_aggr_tbs[i]-dl_aggr_tbs[i-1]))/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "snr", such that snr[i] = pusch_snr[i]
    3. Finds the average of "bitrate_dl" and "snr" ,for these values of "dl_carrierBandwidth" : {state["vars_new"]["dl_carrierBandwidth"]}, {state["vars_current"]["dl_carrierBandwidth"]}
    The SQL query should return me these columns in this order: "dl_carrierBandwidth","Average_of_bitrate_dl", "Average_of_snr". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''

# AFTER
prompt2 = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{yaml.safe_load(open('config.yaml', 'r'))['table_name']}" with columns "tstamp", "rtt_latency", "dl_carrierBandwidth", "throughput_bytes".
    Write the SQL query which does the following:
    1. Makes another new column called "throughput", such that throughput[i] = max(0, (throughput_bytes[i]-throughput_bytes[i-1])/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "latency", such that latency[i] = rtt_latency[i]
    3. Finds the average of "throughput" and "latency" ,for these values of "dl_carrierBandwidth" : {state["vars_new"]["dl_carrierBandwidth"]}, {state["vars_current"]["dl_carrierBandwidth"]}
    The SQL query should return me these columns in this order: "dl_carrierBandwidth","Average_of_throughput", "Average_of_latency". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''
```

### Validation Agent - ul_carrierBandwidth

Lines to modify: 1371-1377

```python
# BEFORE
prompt2 = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{yaml.safe_load(open('config.yaml', 'r'))['table_name']}" with columns "tstamp", "dl_harq_round0", "dl_harq_round1", "dl_harq_round2", "dl_harq_round3", "ul_carrierBandwidth", "ul_aggr_tbs".
    Write the SQL query which does the following:
    1. Makes another new column called "bitrate_ul", such that bitrate_ul[i] = max(0, (1000* (ul_aggr_tbs[i]-ul_aggr_tbs[i-1]))/(tstamp[i]-tstamp[i-1]))
    2.  Makes a new column called "retx", such that retx[i] = (1000*(dl_harq_round0[i] + dl_harq_round1[i] + dl_harq_round2[i] + dl_harq_round3[i] - dl_harq_round0[i-1] - dl_harq_round1[i-1] - dl_harq_round2[i-1] - dl_harq_round3[i-1]) )/ (tstamp[i]-tstamp[i-1])
    3. Finds the average of "bitrate_ul" and "retx" ,for these values of "ul_carrierBandwidth" : {state["vars_new"]["ul_carrierBandwidth"]}, {state["vars_current"]["ul_carrierBandwidth"]}
    The SQL query should return me these columns in this order: "ul_carrierBandwidth","Average_of_bitrate_ul", "Average_of_retx". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''

# AFTER
prompt2 = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{yaml.safe_load(open('config.yaml', 'r'))['table_name']}" with columns "tstamp", "rtt_latency", "ul_carrierBandwidth", "throughput_bytes".
    Write the SQL query which does the following:
    1. Makes another new column called "throughput", such that throughput[i] = max(0, (throughput_bytes[i]-throughput_bytes[i-1])/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "latency", such that latency[i] = rtt_latency[i]
    3. Finds the average of "throughput" and "latency" ,for these values of "ul_carrierBandwidth" : {state["vars_new"]["ul_carrierBandwidth"]}, {state["vars_current"]["ul_carrierBandwidth"]}
    The SQL query should return me these columns in this order: "ul_carrierBandwidth","Average_of_throughput", "Average_of_latency". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''
```

### Validation Agent - att_tx

Lines to modify: 1469-1475

```python
# BEFORE
prompt2 = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{yaml.safe_load(open('config.yaml', 'r'))['table_name']}" with columns "tstamp", "pusch_snr", "att_tx", "dl_aggr_tbs".
    Write the SQL query which does the following:
    1. Makes another new column called "bitrate_dl", such that bitrate_dl[i] = max(0, (1000* (dl_aggr_tbs[i]-dl_aggr_tbs[i-1]))/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "snr", such that snr[i] = pusch_snr[i]
    3. Finds the average of "bitrate_dl" and "snr" ,for these values of "att_tx" : {state["vars_new"]["att_tx"]}, {state["vars_current"]["att_tx"]}
    The SQL query should return me these columns in this order: "att_tx","Average_of_bitrate_dl", "Average_of_snr". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''

# AFTER
prompt2 = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{yaml.safe_load(open('config.yaml', 'r'))['table_name']}" with columns "tstamp", "rtt_latency", "att_tx", "throughput_bytes".
    Write the SQL query which does the following:
    1. Makes another new column called "throughput", such that throughput[i] = max(0, (throughput_bytes[i]-throughput_bytes[i-1])/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "latency", such that latency[i] = rtt_latency[i]
    3. Finds the average of "throughput" and "latency" ,for these values of "att_tx" : {state["vars_new"]["att_tx"]}, {state["vars_current"]["att_tx"]}
    The SQL query should return me these columns in this order: "att_tx","Average_of_throughput", "Average_of_latency". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''
```

### Validation Agent - att_rx

Lines to modify: 1565-1571

```python
# BEFORE
prompt2 = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{yaml.safe_load(open('config.yaml', 'r'))['table_name']}" with columns "tstamp", "dl_harq_round0", "dl_harq_round1", "dl_harq_round2", "dl_harq_round3", "att_rx", "ul_aggr_tbs".
    Write the SQL query which does the following:
    1. Makes another new column called "bitrate_ul", such that bitrate_ul[i] = max(0, (1000* (ul_aggr_tbs[i]-ul_aggr_tbs[i-1]))/(tstamp[i]-tstamp[i-1]))
    2.  Makes a new column called "retx", such that retx[i] = (1000*(dl_harq_round0[i] + dl_harq_round1[i] + dl_harq_round2[i] + dl_harq_round3[i] - dl_harq_round0[i-1] - dl_harq_round1[i-1] - dl_harq_round2[i-1] - dl_harq_round3[i-1]) )/ (tstamp[i]-tstamp[i-1])
    3. Finds the average of "bitrate_ul" and "retx" ,for these values of "att_rx" : {state["vars_new"]["att_rx"]}, {state["vars_current"]["att_rx"]}
    The SQL query should return me these columns in this order: "att_rx","Average_of_bitrate_ul", "Average_of_retx". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''

# AFTER
prompt2 = f''' Your task is to create a SQL query, execute it using the execute_xapp_sql tool EXACTLY ONCE, and return the resulting answer dataframe. \
    Do not make multiple calls to the tool. 
    There is a table called "{yaml.safe_load(open('config.yaml', 'r'))['table_name']}" with columns "tstamp", "rtt_latency", "att_rx", "throughput_bytes".
    Write the SQL query which does the following:
    1. Makes another new column called "throughput", such that throughput[i] = max(0, (throughput_bytes[i]-throughput_bytes[i-1])/(tstamp[i]-tstamp[i-1]))
    2. Makes a new column called "latency", such that latency[i] = rtt_latency[i]
    3. Finds the average of "throughput" and "latency" ,for these values of "att_rx" : {state["vars_new"]["att_rx"]}, {state["vars_current"]["att_rx"]}
    The SQL query should return me these columns in this order: "att_rx","Average_of_throughput", "Average_of_latency". 
    You should only print the dataframe, with column names, received from the execute_xapp_sql tool in following format: "data_frame : ,explanation: "'''
```

## Step 4: Update Weighted Average Logic

File: agentic_llm_workflow/tools.py  
Lines to modify: 131-179

```python
# BEFORE (Current function signature)
def calc_weighted_average(df: Annotated[dict, "Input DataFrame (in dict format)"], weight1: Annotated[float, "Weight for column index 1"],  weight2: Annotated[float, "Weight for column index 2"], current_param_value: Annotated[int, "Value to match in the first column (used as pivot)"]):
    """
    Calculates relative Weighted Average Gains based on a pivot parameter value.
    Args:
        df (dict): Input DataFrame (in dictionary format) with 3 columns:
                   - First column: Parameter values
                   - Second column: First KPI
                   - Third column: Second KPI
        weight1 (float): Weight applied to the second column (First KPI).
        weight2 (float): Weight applied to the third column (Second KPI).
        current_param_value (int): Parameter value to use as the pivot for percentage calculations.
    Returns:
        str: Formatted string of the resulting DataFrame showing percentage changes and weighted gains.
    """

# AFTER (Updated for new KPIs)
def calc_weighted_average(df: Annotated[dict, "Input DataFrame (in dict format)"], weight1: Annotated[float, "Weight for throughput KPI"],  weight2: Annotated[float, "Weight for latency KPI"], current_param_value: Annotated[int, "Value to match in the first column (used as pivot)"]):
    """
    Calculates relative Weighted Average Gains based on a pivot parameter value.
    Args:
        df (dict): Input DataFrame (in dictionary format) with 3 columns:
                   - First column: Parameter values
                   - Second column: Throughput KPI
                   - Third column: Latency KPI
        weight1 (float): Weight applied to the second column (Throughput KPI).
        weight2 (float): Weight applied to the third column (Latency KPI).
        current_param_value (int): Parameter value to use as the pivot for percentage calculations.
    Returns:
        str: Formatted string of the resulting DataFrame showing percentage changes and weighted gains.
    """
```

Lines to modify: 164-168 (Column naming)

```python
# BEFORE
changed_row = {
    f"Change_in_{columns[0]}_value": f"{current_param_value}_to_{row.iloc[0]}",
    f"%_increase_in_{columns[1]}": (row[columns[1]] - pivot_row[columns[1]].values[0])*100/denom_col1,
    f"%_increase_in_{columns[2]}": (row[columns[2]] - pivot_row[columns[2]].values[0])*100/denom_col2,
}

# AFTER
changed_row = {
    f"Change_in_{columns[0]}_value": f"{current_param_value}_to_{row.iloc[0]}",
    f"%_increase_in_{columns[1]}": (row[columns[1]] - pivot_row[columns[1]].values[0])*100/denom_col1,
    f"%_decrease_in_{columns[2]}": (row[columns[2]] - pivot_row[columns[2]].values[0])*100/denom_col2,  # Note: latency should decrease
}
```

## Step 5: Update UI Display

File: telco_planner_ui.py  
Lines to modify: 439-440

```python
# BEFORE
map_kpi_headings = {"bitrate_DL": "DL Bitrate", "bitrate_UL": "UL Bitrate", "snr": "Layer 1 SNR", "retx": "Number of Retransmissions requested by the UE"}
map_kpis = {"bitrate_DL": "DL Bitrate", "bitrate_UL": "UL Bitrate", "snr": "SNR", "retx": "Number of Retransmissions requested by the UE"}

# AFTER
map_kpi_headings = {"throughput": "Network Throughput", "latency": "Round-Trip Latency"}
map_kpis = {"throughput": "Network Throughput", "latency": "Round-Trip Latency"}
```

Lines to modify: 584-585 (Agent explanation text)

```python
# BEFORE
3. The '% increase in SNR' increase is favoured, and is given weight {weight2} to calculate the weighted average gain.
4. The '% increase Bit Rate' is favoured and given a weight of {weight1} in the weighted average gain.

# AFTER
3. The '% decrease in Latency' is favoured, and is given weight {weight2} to calculate the weighted average gain.
4. The '% increase in Throughput' is favoured and given a weight of {weight1} in the weighted average gain.
```

## Step 6: Update Historical Data

File: data/historical_data.csv  
Replace the entire CSV file with new structure:

```csv
Parameter,Value,name,throughput,latency,mcs_DL,txo,mcs_UL,rxko_gNB,rxok,LDPC_iterations
P0 Nominal,-86,P0Nominal-86,150.5,25.3,19,4,10,0,1,1
P0 Nominal,-90,P0Nominal-90,145.2,28.1,18,5,9,0,1,1
P0 Nominal,-94,P0Nominal-94,140.8,31.2,17,6,8,0,1,2
...
```

## Step 7: Update Agent Explanation Prompts

File: agentic_llm_workflow/agents.py  
Lines to modify: 580-586 (Configuration Agent explanation)

```python
# BEFORE
3. The '% increase in SNR' increase is favoured, and is given weight {weight2} to calculate the weighted average gain.
4. The '% increase Bit Rate' is favoured and given a weight of {weight1} in the weighted average gain.

# AFTER
3. The '% decrease in Latency' is favoured, and is given weight {weight2} to calculate the weighted average gain.
4. The '% increase in Throughput' is favoured and given a weight of {weight1} in the weighted average gain.
```
