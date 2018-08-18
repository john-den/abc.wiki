USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_cmc_cspi_cs_plan(
GRGR_CK                 INT,   
CSCS_ID                 VARCHAR(4),  
CSPD_CAT                VARCHAR(1),  
CSPI_ID                 VARCHAR(8),  
CSPI_EFF_DT             TIMESTAMP, 
CSPI_TERM_DT            TIMESTAMP,
PDPD_ID                 VARCHAR(8),  
CSPI_SEL_IND            VARCHAR(1),  
CSPI_FI                 VARCHAR(1),  
CSPI_GUAR_DT            TIMESTAMP, 
CSPI_GUAR_PER_MOS       INT,    
CSPI_GUAR_IND           VARCHAR(1),  
PMAR_PFX                VARCHAR(4),  
WMDS_SEQ_NO             INT,    
CSPI_OPEN_BEG_MMDD      INT,    
CSPI_OPEN_END_MMDD      INT,    
GPAI_ID                 VARCHAR(8),  
CSPI_ITS_PREFIX         VARCHAR(3),  
CSPI_AGE_CALC_METH      VARCHAR(1),  
CSPI_CARD_STOCK         VARCHAR(10), 
CSPI_MCTR_CTYP          VARCHAR(4),  
CSPI_HEDIS_CEBREAK      VARCHAR(1),  
CSPI_HEDIS_DAYS         INT,    
CSPI_PDPD_BEG_MMDD      INT,    
CSPI_PDPD_CO_MNTH       INT,    
NWST_PFX                VARCHAR(4),  
CVST_PFX                VARCHAR(4),  
HSAI_ID                 VARCHAR(8),  
CSPI_POSTPONE_IND       VARCHAR(1),  
GRDC_PFX                VARCHAR(4),  
UTED_PFX                VARCHAR(4),  
VBBR_ID                 VARCHAR(8),  
SVBL_ID                 VARCHAR(4),  
CSPI_LOCK_TOKEN         INT,    
ATXR_SOURCE_ID          TIMESTAMP, 
SYS_LAST_UPD_DTM                TIMESTAMP, 
SYS_USUS_ID                     VARCHAR(48), 
SYS_DBUSER_ID                   VARCHAR(48), 
CSPI_SEC_PLAN_CD_NVL            VARCHAR(2),   
 audit_updt_ts                  string,                                                                    
 audit_create_dt                string,                                                                   
 audit_job_ctrl_id              string,                                                                   
 src_sys_id                     string,                                                                   
 tran_type                      string,                                                                   
 tran_period                    string,                                                                   
 pk_hash_key                    string,                                                                   
 bdf_load_log_key               string,                                                                   
 bdf_sor_cd                     string,                                                                   
 guid                           string,                                                                   
 load_dtm                       TIMESTAMP,                                                                   
 trnsctn_cd                     string,                                                                   
 bdf_lob_cd                     string,                                                                   
 bdf_scrty_lvl_cd               string,                                                                   
 bdf_extrnl_load_cd             string )                                                                   
 PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_cmc_cspi_cs_plan'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
);


USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_cmc_grgr_group (
GRGR_CK              INT,   
CICI_ID              VARCHAR(2),  
GRGR_ID              VARCHAR(8),  
PAGR_CK              INT,   
GRGR_NAME            VARCHAR(50), 
GRGR_ADDR1           VARCHAR(40), 
GRGR_ADDR2           VARCHAR(40), 
GRGR_ADDR3           VARCHAR(40), 
GRGR_CITY            VARCHAR(19), 
GRGR_STATE           VARCHAR(2),  
GRGR_ZIP             VARCHAR(11), 
GRGR_COUNTY          VARCHAR(20), 
GRGR_CTRY_CD         VARCHAR(4),  
GRGR_PHONE           VARCHAR(20), 
GRGR_PHONE_EXT       VARCHAR(4),  
GRGR_FAX             VARCHAR(20), 
GRGR_FAX_EXT         VARCHAR(4),  
GRGR_EMAIL           VARCHAR(40), 
GRGR_MCTR_TYPE       VARCHAR(4),  
GRGR_MCTR_VIP        VARCHAR(4),  
MCAR_AREA_ID         VARCHAR(4),  
CSCS_ID              VARCHAR(4),  
GRGR_STS             VARCHAR(2),  
GRGR_ORIG_EFF_DT     TIMESTAMP, 
GRGR_TERM_DT         TIMESTAMP, 
GRGR_MCTR_TRSN       VARCHAR(4),  
EXCD_ID              VARCHAR(3),  
GRGR_RNST_DT         TIMESTAMP, 
GRGR_CONV_DT         TIMESTAMP,
GRGR_RENEW_MMDD      INT,   
GRGR_PREV_ANNV_DT    TIMESTAMP, 
GRGR_CURR_ANNV_DT    TIMESTAMP ,
GRGR_NEXT_ANNV_DT    TIMESTAMP, 
GRGR_MCTR_PTYP       VARCHAR(4),  
GRGR_UNDW_USUS_ID    VARCHAR(10), 
GRGR_CAP_IND         VARCHAR(1),  
GRGR_LAST_CAP_DT     TIMESTAMP, 
GRGR_CAP_BAT_STS     INT,   
GRGR_BILL_LEVEL      VARCHAR(1),  
GRGR_LMT_ADJ_MOS     INT,
GRGR_BL_CONV_DT      TIMESTAMP ,
GRGR_NAME_XLOW       VARCHAR(8),  
GRGR_CITY_XLOW       VARCHAR(8),  
GRGR_MCTR_LANG       VARCHAR(4),  
GRGR_EXTN_ADDR_IND   VARCHAR(1),  
WMDS_SEQ_NO          INT,    
GRGR_TOTAL_EMPL      INT,   
GRGR_TOTAL_ELIG      INT,  
GRGR_TOTAL_CONTR     INT,   
GRGR_POL_NO          VARCHAR(30), 
CRCY_ID              VARCHAR(12), 
GRGR_EIN             VARCHAR(9),  
GRGR_ERIS_MMDD       INT,    
GRGR_RECD_DT         TIMESTAMP, 
GRGR_DEN_CHT_IND     VARCHAR(1),  
GRGR_CAP_CONV_DT     INT, 
GRGR_RUNOUT_DT       TIMESTAMP, 
GRGR_RUNOUT_EXCD     VARCHAR(3),  
GRGR_TRANS_ACCEPT    VARCHAR(1),  
GRGR_ITS_CODE        VARCHAR(4),  
GRGR_AUTONUM_IND     VARCHAR(1),  
GRGR_CONT_EFF_DT     TIMESTAMP,
GRGR_TERM_PREM_MOS   INT,
GRGR_RNST_TYPE       VARCHAR(1),
GRGR_RNST_VAL        INT,  
GRGR_LOCK_TOKEN      INT,    
ATXR_SOURCE_ID       TIMESTAMP, 
SYS_LAST_UPD_DTM     TIMESTAMP,
SYS_USUS_ID          VARCHAR(48),
SYS_DBUSER_ID        VARCHAR(48), 
audit_updt_ts                   TIMESTAMP, 
audit_create_dt                 TIMESTAMP,
audit_job_ctrl_id               string, 
src_sys_id                      string, 
tran_type                       string, 
tran_period                     string,
pk_hash_key                     string, 
bdf_load_log_key                string, 
bdf_sor_cd                      string,
guid                            string,  
load_dtm                       TIMESTAMP,  
trnsctn_cd                      string, 
bdf_lob_cd                      string, 
bdf_scrty_lvl_cd                string,  
bdf_extrnl_load_cd              string )  
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_cmc_grgr_group'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1');
  
  USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_cmc_mepe_prcs_elig (
MEME_CK             INT,   
CSPD_CAT            VARCHAR(1),  
MEPE_EFF_DT         TIMESTAMP, 
MEPE_TERM_DT        TIMESTAMP, 
MEPE_CREATE_DTM     TIMESTAMP, 
CSCS_ID             VARCHAR(4),  
GRGR_CK             INT,   
SGSG_CK             INT,   
CSPI_ID             VARCHAR(8),  
PDPD_ID             VARCHAR(8),  
MEPE_ELIG_IND       VARCHAR(1),  
EXCD_ID             VARCHAR(3),  
MEPE_MCTR_RSN       VARCHAR(4),  
MEPE_SYS_INEL_CD    VARCHAR(4),  
MEPE_FI             VARCHAR(1),  
MEPE_ELIG_OVR_IND   VARCHAR(1),  
MEPE_HAS_MEDX_IND   VARCHAR(1),  
MEPE_HAS_WARN_CD    VARCHAR(1),  
MEPE_PRCS_STS       VARCHAR(2),  
MEPE_SOURCE         VARCHAR(1),  
MEPE_PLAN_ENTRY_DT  TIMESTAMP, 
MEPE_LOCK_TOKEN     INT, 
audit_updt_ts           TIMESTAMP,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string)
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_cmc_mepe_prcs_elig'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
);


USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_cmc_meme_member (
MEME_CK                 INT,   
GRGR_CK                 INT,   
SBSB_CK                 INT,   
MEME_SFX                INT,   
MEME_REL                VARCHAR(1),  
MEME_ID_NAME            VARCHAR(6),  
MEME_LAST_NAME          VARCHAR(35), 
MEME_FIRST_NAME         VARCHAR(15), 
MEME_MID_INIT           VARCHAR(1),  
MEME_TITLE              VARCHAR(10), 
MEME_ORIG_EFF_DT        TIMESTAMP, 
MEME_SSN                VARCHAR(9),  
MEME_SEX                VARCHAR(1),  
MEME_BIRTH_DT           TIMESTAMP,
MEME_WRK_PHONE          VARCHAR(20), 
MEME_WRK_PHONE_EXT      VARCHAR(4),  
MEME_MCTR_STS           VARCHAR(4),  
MEME_MCTR_LANG          VARCHAR(4),  
MEME_RECORD_NO          VARCHAR(11), 
MEME_LATE_ENR_IND       VARCHAR(1),  
MEME_MARITAL_STATUS     VARCHAR(1),  
MEME_HICN               VARCHAR(12), 
MEME_MEDCD_NO           VARCHAR(20), 
MEME_FAM_LINK_ID        VARCHAR(12), 
SBAD_TYPE_HOME          VARCHAR(1),  
SBAD_TYPE_MAIL          VARCHAR(1),  
SBAD_TYPE_WORK          VARCHAR(1),  
MEME_LAST_NAME_XLOW     VARCHAR(8),  
MEME_CCC_START_DT       TIMESTAMP, 
MEME_CCC_END_DT         TIMESTAMP, 
MEME_PREX_EFF_DT        TIMESTAMP, 
MEME_PRX_CRED_DAYS      INT,   
MEME_EXC_CRED_DAYS      INT,    
MEME_MCTR_ATYP          VARCHAR(4),  
MEME_ELIG_DT            TIMESTAMP, 
MEME_QUALIFY_DT         TIMESTAMP, 
MEME_NEW_SIG_DT         TIMESTAMP, 
MEME_PRBL_IND           VARCHAR(1),  
MEME_PRBL_EFF_DT        TIMESTAMP, 
MEME_EOI_TERM_DT        TIMESTAMP, 
MEME_PREX_TERM_DT       TIMESTAMP, 
MEME_PREX_LIMIT1        INT,   
MEME_PREX_LIMIT2        INT,    
MEME_PREX_LIMIT3        INT,    
MCRL_MEME_CREL_CD       VARCHAR(2),  
MEME_HIST_LINK_ID       VARCHAR(12), 
MEME_CELL_PHONE         VARCHAR(20), 
MEME_HEALTH_ID          VARCHAR(80), 
MEME_LOCK_TOKEN         INT,    
ATXR_SOURCE_ID          TIMESTAMP, 
SYS_LAST_UPD_DTM                TIMESTAMP, 
SYS_USUS_ID                     VARCHAR(48), 
SYS_DBUSER_ID                   VARCHAR(48), 
audit_updt_ts           TIMESTAMP,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string )
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_cmc_meme_member'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
);

USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_cmc_memd_mecr_detl (
MEME_CK             INT,   
MEMD_EVENT_CD       VARCHAR(4),  
MEMD_HCFA_EFF_DT    TIMESTAMP, 
GRGR_CK             INT,   
MEMD_HCFA_TERM_DT   TIMESTAMP, 
MEMD_INPUT_DT       TIMESTAMP, 
MEMD_EVENT_EFF_DT   TIMESTAMP, 
MEMD_EVENT_TERM_DT  TIMESTAMP,
MEMD_MCTR_MCST      VARCHAR(4),  
MEMD_MCTR_MCCT      VARCHAR(4),  
MEME_HICN           VARCHAR(12), 
BGBG_CK             INT,   
MRAC_CAT            VARCHAR(4),  
MEMD_RA_PRTA_FCTR   INT,  
MEMD_RA_PRTB_FCTR   INT,   
MEMD_SIG_DT         TIMESTAMP, 
MEMD_ELECT_TYPE     VARCHAR(1),  
MEMD_MCTR_PBP       VARCHAR(4),  
MEMD_SEGMENT_ID     VARCHAR(3),  
MEMD_RA_PRTD_FCTR   INT,   
MEMD_RA_FCTR_TYPE   VARCHAR(2),  
MEMD_PREM_WH_OPT    VARCHAR(1),  
MEMD_PRTC_PREM      INT, 
MEMD_PRTD_PREM      INT, 
MEMD_PRIOR_COM_OVR  VARCHAR(1), 
MEMD_ENRL_SOURCE    VARCHAR(1),  
MEMD_UNCOV_MOS      INT,  
MEMD_RX_ID          VARCHAR(20), 
MEMD_MCTR_RX_GROUP  VARCHAR(4),  
MEMD_MCTR_RXBIN     VARCHAR(4),  
MEMD_MCTR_RXPCN     VARCHAR(4),  
MEMD_COB_IND        VARCHAR(1),  
MEMD_COB_RX_ID      VARCHAR(20), 
MEMD_COB_RX_GROUP   VARCHAR(15), 
MEMD_COB_RXBIN      VARCHAR(6),  
MEMD_COB_RXPCN      VARCHAR(10), 
MEMD_PARTD_SBSDY    VARCHAR(3),  
MEMD_COPAY_CAT      VARCHAR(1),  
MEMD_LICS_SBSDY     	INT, 
MEMD_LATE_PENALTY   INT,
MEMD_LATE_WAIV_AMT  INT,
MEMD_LATE_SBSDY     INT,
MEMD_MSP_CD         VARCHAR(1), 
MEMD_RAD_FCTR_TYPE  VARCHAR(2),  
MEMD_LOCK_TOKEN     INT,
ATXR_SOURCE_ID      TIMESTAMP, 
audit_updt_ts           TIMESTAMP,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string )
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_cmc_memd_mecr_detl'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
);


USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_cmc_mctr_cd_trans (
MCTR_ENTITY       VARCHAR(4),   
MCTR_TYPE         VARCHAR(4),   
MCTR_VALUE        VARCHAR(4),   
MCTR_DESC         VARCHAR(255), 
MCTR_FILTER       VARCHAR(4),   
MCTR_VALUE_SIZE   INT,    
MCTR_SORT         INT,    
MCTR_LOCK_TOKEN   INT,     
ATXR_SOURCE_ID    TIMESTAMP,  
SYS_LAST_UPD_DTM          TIMESTAMP,  
SYS_USUS_ID               VARCHAR(48),  
SYS_DBUSER_ID             VARCHAR(48), 
audit_updt_ts           TIMESTAMP,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string )
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_cmc_mctr_cd_trans'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
);


USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_cmc_mepr_prim_prov (
MEME_CK            INT,   
MEPR_PCP_TYPE      VARCHAR(2), 
MEPR_EFF_DT        TIMESTAMP, 
MEPR_TERM_DT       TIMESTAMP, 
MEPR_MCTR_TRSN     VARCHAR(4),  
MEPR_MCTR_ORSN     VARCHAR(4),  
MEPR_MCTR_ERSN     VARCHAR(4),  
GRGR_CK            INT,   
PRPR_ID            VARCHAR(12), 
MEPR_SOURCE        VARCHAR(1),  
MEPR_DEMGRPHC_IND  VARCHAR(1),  
MEPR_CR_EFF_DT     TIMESTAMP, 
MEPR_CR_TERM_DT    TIMESTAMP, 
MEPR_CAP_REL_ENT   VARCHAR(12), 
PDPD_CAP_RET_MOS   INT,    
MEPR_LOCK_TOKEN    INT,    
ATXR_SOURCE_ID     TIMESTAMP, 
SYS_LAST_UPD_DTM           TIMESTAMP, 
SYS_USUS_ID                VARCHAR(48), 
SYS_DBUSER_ID              VARCHAR(48),
audit_updt_ts           TIMESTAMP,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string )
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_cmc_mepr_prim_prov'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
);

USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.prov_gbdfacets_cmc_prad_address (
PRAD_ID               VARCHAR(12),  
PRAD_TYPE             VARCHAR(3),   
PRAD_EFF_DT           TIMESTAMP,  
PRAD_TERM_DT          TIMESTAMP,  
PRAD_ADDR1            VARCHAR(40),  
PRAD_ADDR2            VARCHAR(40),  
PRAD_ADDR3            VARCHAR(40),  
PRAD_CITY             VARCHAR(19),  
PRAD_STATE            VARCHAR(2),   
PRAD_ZIP              VARCHAR(11),  
PRAD_COUNTY           VARCHAR(20),  
PRAD_CTRY_CD          VARCHAR(4),   
PRAD_PHONE            VARCHAR(20),  
PRAD_PHONE_EXT        VARCHAR(4),   
PRAD_FAX              VARCHAR(20),  
PRAD_FAX_EXT          VARCHAR(4),   
PRAD_EMAIL            VARCHAR(40),  
PRAD_HD_IND           VARCHAR(1),   
PRAD_PRACTICE_IND     VARCHAR(1),   
PRAD_CITY_XLOW        VARCHAR(8),   
PRAD_TYPE_MAIL        VARCHAR(3),   
PRAD_MCTR_TRSN        VARCHAR(4),   
PRAD_DIRECTORY_IND    VARCHAR(1),   
PRAD_LONG             INT,    
PRAD_LAT              INT,    
PRAD_GEO_RTRN_CD      VARCHAR(3),   
PRAD_LOCK_TOKEN       INT,   
ATXR_SOURCE_ID        TIMESTAMP,  
SYS_LAST_UPD_DTM              TIMESTAMP,  
SYS_USUS_ID                   VARCHAR(48),  
SYS_DBUSER_ID                 VARCHAR(48),  
audit_updt_ts           TIMESTAMP,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string )
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/prov_gbdfacets_cmc_prad_address'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
);

USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.clm_gbdfacets_cmc_prad_address (
PRAD_ID               VARCHAR(12),  
PRAD_TYPE             VARCHAR(3),   
PRAD_EFF_DT           TIMESTAMP,  
PRAD_TERM_DT          TIMESTAMP,  
PRAD_ADDR1            VARCHAR(40),  
PRAD_ADDR2            VARCHAR(40),  
PRAD_ADDR3            VARCHAR(40),  
PRAD_CITY             VARCHAR(19),  
PRAD_STATE            VARCHAR(2),   
PRAD_ZIP              VARCHAR(11),  
PRAD_COUNTY           VARCHAR(20),  
PRAD_CTRY_CD          VARCHAR(4),   
PRAD_PHONE            VARCHAR(20),  
PRAD_PHONE_EXT        VARCHAR(4),   
PRAD_FAX              VARCHAR(20),  
PRAD_FAX_EXT          VARCHAR(4),   
PRAD_EMAIL            VARCHAR(40),  
PRAD_HD_IND           VARCHAR(1),   
PRAD_PRACTICE_IND     VARCHAR(1),   
PRAD_CITY_XLOW        VARCHAR(8),   
PRAD_TYPE_MAIL        VARCHAR(3),   
PRAD_MCTR_TRSN        VARCHAR(4),   
PRAD_DIRECTORY_IND    VARCHAR(1),   
PRAD_LONG             INT,    
PRAD_LAT              INT,    
PRAD_GEO_RTRN_CD      VARCHAR(3),   
PRAD_LOCK_TOKEN       INT,   
ATXR_SOURCE_ID        TIMESTAMP,  
SYS_LAST_UPD_DTM              TIMESTAMP,  
SYS_USUS_ID                   VARCHAR(48),  
SYS_DBUSER_ID                 VARCHAR(48),  
audit_updt_ts           TIMESTAMP,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string )
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/clm_gbdfacets_cmc_prad_address'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
);

USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_cmc_plds_plan_desc (
CSPI_ID           VARCHAR(8),  
PLDS_DESC         VARCHAR(70), 
PLDS_LOCK_TOKEN   INT, 
ATXR_SOURCE_ID    TIMESTAMP, 
SYS_LAST_UPD_DTM          TIMESTAMP, 
SYS_USUS_ID               VARCHAR(48), 
SYS_DBUSER_ID             VARCHAR(48), 
audit_updt_ts           TIMESTAMP,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string)
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_cmc_plds_plan_desc'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
);


USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_cmc_pdpd_product(
PDPD_ID                VARCHAR(8),  
PDPD_EFF_DT            TIMESTAMP, 
PDPD_TERM_DT           TIMESTAMP, 
PDPD_RISK_IND          VARCHAR(1), 
LOBD_ID                VARCHAR(4),  
LOBD_ALT_RISK_ID       VARCHAR(4),
PDPD_ACC_SFX           VARCHAR(4) ,  
PDPD_OPTS              VARCHAR(4) , 
PDPD_CAP_POP_LVL       VARCHAR(1), 
PDPD_CAP_RET_MOS       INT ,   
PDPD_MCTR_CCAT         VARCHAR(4) , 
PDPD_LOCK_TOKEN        INT,
ATXR_SOURCE_ID         TIMESTAMP , 
SYS_LAST_UPD_DTM               TIMESTAMP ,
SYS_USUS_ID                    VARCHAR(48) ,
SYS_DBUSER_ID                  VARCHAR(48) ,
PDPD_ACC_SHDW_SFX_NVL          VARCHAR(4) , 
audit_updt_ts           TIMESTAMP,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string )
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_cmc_pdpd_product'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
) ;


USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.prov_gbdfacets_cmc_prcp_comm_prac (
PRCP_ID              VARCHAR(12), 
PRCP_SSN             VARCHAR(9) , 
PRCP_LAST_NAME       VARCHAR(35) , 
PRCP_FIRST_NAME      VARCHAR(15) ,
PRCP_MID_INIT        VARCHAR(1) , 
PRCP_TITLE           VARCHAR(10) ,
PRCP_SEX             VARCHAR(1) , 
PRCP_BIRTH_DT        TIMESTAMP ,
PRCP_LAST_CHAN_DTM   TIMESTAMP ,
PRCP_TIER_NO         INT,
PRCP_LAST_NAME_XLOW  VARCHAR(8),  
PRCP_MCCY_CTRY       VARCHAR(4) , 
PRCR_ID              VARCHAR(12) , 
PRCP_MCTR_LANG       VARCHAR(4) , 
PRCP_EXTN_ADDR_IND   VARCHAR(1) , 
PRCP_NPI             VARCHAR(10) ,
PRCP_TERM_DT         TIMESTAMP,
PRCP_MCTR_TRSN       VARCHAR(4),  
PRCP_LOCK_TOKEN      INT    ,
ATXR_SOURCE_ID       TIMESTAMP, 
SYS_LAST_UPD_DTM             TIMESTAMP ,
SYS_USUS_ID                  VARCHAR(48) , 
SYS_DBUSER_ID                VARCHAR(48) ,
audit_updt_ts           TIMESTAMP,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string)
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/prov_gbdfacets_cmc_prcp_comm_prac'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
) ;


USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.clm_gbdfacets_cmc_prpr_prov (
PRPR_ID                VARCHAR(12),
PRPR_ENTITY            VARCHAR(1), 
PRCR_ID                VARCHAR(12),  
TPCT_MCTR_TCAT         VARCHAR(1),   
PRPR_PAY_CL_METH       VARCHAR(1),   
PRPR_MCTR_TYPE         VARCHAR(4),   
PRPR_MCTR_PRTY         VARCHAR(4),   
PRCF_MCTR_SPEC         VARCHAR(4),   
PRPR_NAME              VARCHAR(55),  
PRPR_NPI               VARCHAR(10),  
PRCP_ID                VARCHAR(12),  
PRAD_ID                VARCHAR(12),  
PRAD_TYPE_CHECK        VARCHAR(3),   
PRAD_TYPE_PRIM         VARCHAR(3),   
MCTN_ID                VARCHAR(9),   
PRPR_STS               VARCHAR(2),   
PRPR_MCTR_REV          VARCHAR(4),   
PRPR_PREAUTH_IND       VARCHAR(1),   
PRPR_PAY_HOLD_DT       TIMESTAMP,  
PRPR_OPTS              VARCHAR(8),   
PRPR_CL_EFT_IND        VARCHAR(1),  
PRPR_CAP_EFT_IND       VARCHAR(1),  
PRPR_NAME_XLOW         VARCHAR(8),  
PRPR_LAST_CHAN_DTM     TIMESTAMP,  
PRPR_MCTR_LANG         VARCHAR(4),   
PRPR_EXTN_ADDR_IND     VARCHAR(1) ,  
MCBR_CK                INT ,  
USUS_ID                VARCHAR(10), 
CRCY_ID                VARCHAR(12) , 
PRPR_TERM_DT           TIMESTAMP, 
PRPR_MCTR_TRSN         VARCHAR(4),   
PRPR_TAXONOMY_CD       VARCHAR(12),  
PRPR_EDI_DEST_ID       VARCHAR(15) , 
PRPR_EDI_DEST_QUAL     VARCHAR(2),
PRPR_RA_DEST_IND       VARCHAR(1) ,
PRPR_CLRNGHOUSE_ID     VARCHAR(30),  
PRPR_LAST_MCPA_DTM     TIMESTAMP ,  
PRPR_PR_RED_CD         VARCHAR(1) ,  
PRCF_MCTR_SPEC2        VARCHAR(4) , 
PRPR_MCTR_VAL1         VARCHAR(4) , 
PRPR_MCTR_VAL2         VARCHAR(4) ,  
PRPR_RMT_TRANS_CD      VARCHAR(2) ,  
PRPR_RMT_DEL_NAME      VARCHAR(50) ,  
PRPR_RMT_COMM_NO       VARCHAR(256), 
PRPR_LOCK_TOKEN        INT,     
ATXR_SOURCE_ID         TIMESTAMP ,  
SYS_LAST_UPD_DTM               TIMESTAMP ,  
SYS_USUS_ID                    VARCHAR(48),  
SYS_DBUSER_ID                  VARCHAR(48), 
PRPR_PA_RA_END_DT_NVL          TIMESTAMP, 
audit_updt_ts           TIMESTAMP ,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string )
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/clm_gbdfacets_cmc_prpr_prov'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
) ;

USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.prov_gbdfacets_cmc_prpr_prov (
PRPR_ID                VARCHAR(12),
PRPR_ENTITY            VARCHAR(1), 
PRCR_ID                VARCHAR(12),  
TPCT_MCTR_TCAT         VARCHAR(1),   
PRPR_PAY_CL_METH       VARCHAR(1),   
PRPR_MCTR_TYPE         VARCHAR(4),   
PRPR_MCTR_PRTY         VARCHAR(4),   
PRCF_MCTR_SPEC         VARCHAR(4),   
PRPR_NAME              VARCHAR(55),  
PRPR_NPI               VARCHAR(10),  
PRCP_ID                VARCHAR(12),  
PRAD_ID                VARCHAR(12),  
PRAD_TYPE_CHECK        VARCHAR(3),   
PRAD_TYPE_PRIM         VARCHAR(3),   
MCTN_ID                VARCHAR(9),   
PRPR_STS               VARCHAR(2),   
PRPR_MCTR_REV          VARCHAR(4),   
PRPR_PREAUTH_IND       VARCHAR(1),   
PRPR_PAY_HOLD_DT       TIMESTAMP,  
PRPR_OPTS              VARCHAR(8),   
PRPR_CL_EFT_IND        VARCHAR(1),  
PRPR_CAP_EFT_IND       VARCHAR(1),  
PRPR_NAME_XLOW         VARCHAR(8),  
PRPR_LAST_CHAN_DTM     TIMESTAMP,  
PRPR_MCTR_LANG         VARCHAR(4),   
PRPR_EXTN_ADDR_IND     VARCHAR(1) ,  
MCBR_CK                INT ,  
USUS_ID                VARCHAR(10), 
CRCY_ID                VARCHAR(12) , 
PRPR_TERM_DT           TIMESTAMP, 
PRPR_MCTR_TRSN         VARCHAR(4),   
PRPR_TAXONOMY_CD       VARCHAR(12),  
PRPR_EDI_DEST_ID       VARCHAR(15) , 
PRPR_EDI_DEST_QUAL     VARCHAR(2),
PRPR_RA_DEST_IND       VARCHAR(1) ,
PRPR_CLRNGHOUSE_ID     VARCHAR(30),  
PRPR_LAST_MCPA_DTM     TIMESTAMP ,  
PRPR_PR_RED_CD         VARCHAR(1) ,  
PRCF_MCTR_SPEC2        VARCHAR(4) , 
PRPR_MCTR_VAL1         VARCHAR(4) , 
PRPR_MCTR_VAL2         VARCHAR(4) ,  
PRPR_RMT_TRANS_CD      VARCHAR(2) ,  
PRPR_RMT_DEL_NAME      VARCHAR(50) ,  
PRPR_RMT_COMM_NO       VARCHAR(256), 
PRPR_LOCK_TOKEN        INT,     
ATXR_SOURCE_ID         TIMESTAMP ,  
SYS_LAST_UPD_DTM               TIMESTAMP ,  
SYS_USUS_ID                    VARCHAR(48),  
SYS_DBUSER_ID                  VARCHAR(48), 
PRPR_PA_RA_END_DT_NVL          TIMESTAMP, 
audit_updt_ts           TIMESTAMP ,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string )
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/prov_gbdfacets_cmc_prpr_prov'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
) ;

USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.prov_gbdfacets_cmc_prpr_prov (
PRPR_ID                VARCHAR(12),
PRPR_ENTITY            VARCHAR(1), 
PRCR_ID                VARCHAR(12),  
TPCT_MCTR_TCAT         VARCHAR(1),   
PRPR_PAY_CL_METH       VARCHAR(1),   
PRPR_MCTR_TYPE         VARCHAR(4),   
PRPR_MCTR_PRTY         VARCHAR(4),   
PRCF_MCTR_SPEC         VARCHAR(4),   
PRPR_NAME              VARCHAR(55),  
PRPR_NPI               VARCHAR(10),  
PRCP_ID                VARCHAR(12),  
PRAD_ID                VARCHAR(12),  
PRAD_TYPE_CHECK        VARCHAR(3),   
PRAD_TYPE_PRIM         VARCHAR(3),   
MCTN_ID                VARCHAR(9),   
PRPR_STS               VARCHAR(2),   
PRPR_MCTR_REV          VARCHAR(4),   
PRPR_PREAUTH_IND       VARCHAR(1),   
PRPR_PAY_HOLD_DT       TIMESTAMP,  
PRPR_OPTS              VARCHAR(8),   
PRPR_CL_EFT_IND        VARCHAR(1),  
PRPR_CAP_EFT_IND       VARCHAR(1),  
PRPR_NAME_XLOW         VARCHAR(8),  
PRPR_LAST_CHAN_DTM     TIMESTAMP,  
PRPR_MCTR_LANG         VARCHAR(4),   
PRPR_EXTN_ADDR_IND     VARCHAR(1) ,  
MCBR_CK                INT ,  
USUS_ID                VARCHAR(10), 
CRCY_ID                VARCHAR(12) , 
PRPR_TERM_DT           TIMESTAMP, 
PRPR_MCTR_TRSN         VARCHAR(4),   
PRPR_TAXONOMY_CD       VARCHAR(12),  
PRPR_EDI_DEST_ID       VARCHAR(15) , 
PRPR_EDI_DEST_QUAL     VARCHAR(2),
PRPR_RA_DEST_IND       VARCHAR(1) ,
PRPR_CLRNGHOUSE_ID     VARCHAR(30),  
PRPR_LAST_MCPA_DTM     TIMESTAMP ,  
PRPR_PR_RED_CD         VARCHAR(1) ,  
PRCF_MCTR_SPEC2        VARCHAR(4) , 
PRPR_MCTR_VAL1         VARCHAR(4) , 
PRPR_MCTR_VAL2         VARCHAR(4) ,  
PRPR_RMT_TRANS_CD      VARCHAR(2) ,  
PRPR_RMT_DEL_NAME      VARCHAR(50) ,  
PRPR_RMT_COMM_NO       VARCHAR(256), 
PRPR_LOCK_TOKEN        INT,     
ATXR_SOURCE_ID         TIMESTAMP ,  
SYS_LAST_UPD_DTM               TIMESTAMP ,  
SYS_USUS_ID                    VARCHAR(48),  
SYS_DBUSER_ID                  VARCHAR(48), 
PRPR_PA_RA_END_DT_NVL          TIMESTAMP, 
audit_updt_ts           TIMESTAMP ,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string )
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/prov_gbdfacets_cmc_prpr_prov'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
) ;

USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_cmc_sbad_addr (
SBSB_CK           int,   
SBAD_TYPE         VARCHAR(1),  
GRGR_CK           int,  
SBAD_ADDR1        VARCHAR(40), 
SBAD_ADDR2        VARCHAR(40), 
SBAD_ADDR3        VARCHAR(40), 
SBAD_CITY         VARCHAR(19), 
SBAD_STATE        VARCHAR(2),  
SBAD_ZIP          VARCHAR(11), 
SBAD_COUNTY       VARCHAR(20), 
SBAD_CTRY_CD      VARCHAR(4),  
SBAD_PHONE        VARCHAR(20), 
SBAD_PHONE_EXT    VARCHAR(4),  
SBAD_FAX          VARCHAR(20), 
SBAD_FAX_EXT      VARCHAR(4),  
SBAD_EMAIL        VARCHAR(40), 
SBAD_CITY_XLOW    VARCHAR(8),  
SBAD_LOCK_TOKEN   int,    
ATXR_SOURCE_ID    TIMESTAMP, 
SYS_LAST_UPD_DTM          TIMESTAMP, 
SYS_USUS_ID               VARCHAR(48), 
SYS_DBUSER_ID             VARCHAR(48), 
audit_updt_ts           TIMESTAMP,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string)
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_cmc_sbad_addr'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
);

USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_cmc_sbsb_subsc (
SBSB_CK               INT,   
GRGR_CK               INT,   
SBSB_ID               VARCHAR(9), 
SBSB_LAST_NAME        VARCHAR(35) ,
SBSB_FIRST_NAME       VARCHAR(15) ,
SBSB_MID_INIT         VARCHAR(1),  
SBSB_TITLE            VARCHAR(10),
SBSB_ORIG_EFF_DT      TIMESTAMP, 
SBSB_MCTR_STS         VARCHAR(4),  
SBSB_MCTR_VIP         VARCHAR(1),  
SBSB_MCTR_SRSN        VARCHAR(24),  
SBSB_PRCS_STS         VARCHAR(2),  
SBSB_EMPLOY_ID        VARCHAR(10), 
SBSB_HIRE_DT          TIMESTAMP, 
SBSB_RETIRE_DT        TIMESTAMP, 
SBSB_CONV_DT          TIMESTAMP, 
SBSB_FI               VARCHAR(1),  
SBSB_PAY_CL_METH      VARCHAR(1),  
SBSB_EFT_IND          VARCHAR(1),  
SBAD_TYPE_HOME        VARCHAR(1),  
SBAD_TYPE_MAIL        VARCHAR(1),  
SBAD_TYPE_WORK        VARCHAR(1),  
SBSB_LAST_NAME_XLOW   VARCHAR(8),  
MCBR_CK               INT,   
SBSB_SIG_DT           TIMESTAMP, 
SBSB_RECD_DT          TIMESTAMP, 
SBSB_PAY_FSAC_METH    VARCHAR(1), 
SBSB_LOCK_TOKEN       INT,    
ATXR_SOURCE_ID        TIMESTAMP, 
SYS_LAST_UPD_DTM              TIMESTAMP, 
SYS_USUS_ID                   VARCHAR(48), 
SYS_DBUSER_ID                 VARCHAR(48), 
SBSB_MLR_EFT_IND_NVL          VARCHAR(1),
audit_updt_ts           TIMESTAMP,
audit_create_dt         TIMESTAMP,
audit_job_ctrl_id       string,
src_sys_id              string,
tran_type               string,
tran_period             string,
pk_hash_key             string,
bdf_load_log_key        string,
bdf_sor_cd              string,
guid                    string,
load_dtm                TIMESTAMP,
trnsctn_cd              string,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string )
PARTITIONED BY (LOAD_INGSTN_ID STRING)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_cmc_sbsb_subsc'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
);

CREATE EXTERNAL TABLE ${db}.hivetomongo_audit_tbl(
  `btch_load_id`  int,
  `job_nm` string,
  `src_nm` string,
  `tgt_nm` string,
  `start_dtm` string,
  `end_dtm` string,
  `src_rcrd_cnt` string,
  `tgt_rcrd_cnt` string,
  `rjct_rcrd_cnt` string,
  `load_stts` string ) 
  ROW FORMAT DELIMITED
  FIELDS TERMINATED BY '|'
  STORED AS TEXTFILE;
  
CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.pdrx_dbo_esi_client_plantype (
grgr_id                 varchar(10),
cscs_id                 varchar(4),
plantype                varchar(20),
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string,
guid                    string,
pk_hash_key             string,
trnsctn_cd              string,
bdf_sor_cd              string,
bdf_load_log_key        string,
load_dtm                timestamp )
PARTITIONED BY (LOAD_INGSTN_ID string)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/pdrx_dbo_esi_client_plantype'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
) ;


CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_esi_client_plantype (
grgr_id                 varchar(10),
cscs_id                 varchar(4),
plantype                varchar(20),
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string,
guid                    string,
pk_hash_key             string,
trnsctn_cd              string,
bdf_sor_cd              string,
bdf_load_log_key        string,
load_dtm                timestamp )
PARTITIONED BY (LOAD_INGSTN_ID string)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_esi_client_plantype'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
) ;

USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_mcd_plandata (
CONFIG_ADD_YEAR    bigint,
FILENAME	  varchar(15),
GRGR_ID           varchar(8),
CSCS_ID		  varchar(4),
CSPI_ID              varchar(8),
PDPD_ID               varchar (8),
ClientPlanType        varchar(8),
ClientCoverageCode       varchar(10),
PHARMACY_PRODUCT_DESCRIPTION  varchar(100),
RxGroupID              varchar(18),
lastupdated             TIMESTAMP,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string,
guid                    string,
pk_hash_key             string,
trnsctn_cd              string,
bdf_sor_cd              string,
bdf_load_log_key        string,
load_dtm                TIMESTAMP)
PARTITIONED BY (LOAD_INGSTN_ID string)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_mcd_plandata'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
) ;

USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_mcr_plandata (
config_add_year         bigint,
filename                varchar(15),
grgr_id                 varchar(8),
cspi_id                 varchar(8),
pdpd_id                 varchar(8),
contractid              varchar(5),
pbp                     varchar(3),
segment                 varchar(3),
clientplantype          varchar(18),
clientcoveragecode      varchar(10),
rxgroupid               varchar(18),
lastupdated             TIMESTAMP,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string,
guid                    string,
pk_hash_key             string,
trnsctn_cd              string,
bdf_sor_cd              string,
bdf_load_log_key        string,
load_dtm                TIMESTAMP)               
PARTITIONED BY (LOAD_INGSTN_ID string)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_mcr_plandata'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
) ;


USE ${db};

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_nj_partd_optout (
GRGR_ID       varchar(8),
LOAD_DATE       Timestamp,
MEME_MEDCD_NO  varchar(20),
MEME_HICN     varchar(12),
MEME_LAST_NAME    varchar(40),
MEME_FIRST_NAME     varchar(30),
NJ_PDPEnrStartDate    Timestamp,
NJ_PDPEnrEndDate     Timestamp,
NJ_RDSStartDate     Timestamp,
NJ_RDSEndDate       Timestamp,
NJPTDBase_CreateDateTime    Timestamp,
bdf_lob_cd              string,
bdf_scrty_lvl_cd        string,
bdf_extrnl_load_cd      string,
guid                    string,
pk_hash_key             string,
trnsctn_cd              string,
bdf_sor_cd              string,
bdf_load_log_key        string,               
load_dtm                TIMESTAMP)  
PARTITIONED BY (LOAD_INGSTN_ID string)
ROW FORMAT SERDE
  'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
STORED AS INPUTFORMAT
  'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  '${pdr_appz_hdfs_path}/mbrshp_gbdfacets_nj_partd_optout'
TBLPROPERTIES (
  'COLUMN_STATS_ACCURATE'='true',
  'numFiles'='1'
) ;

CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_cmc_cspi_cs_plan_rjct (
`id` string,
  `load_ingstn_id` string,
  `load_dt` string )                                                               
   ROW FORMAT DELIMITED
  FIELDS TERMINATED BY ','
  STORED AS TEXTFILE;
  
  
  CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_cmc_grgr_group_rjct (
`id` string,
  `load_ingstn_id` string,
  `load_dt` string )                                                               
   ROW FORMAT DELIMITED
     FIELDS TERMINATED BY ','
  STORED AS TEXTFILE;
  
  
  CREATE EXTERNAL TABLE IF NOT EXISTS ${db}.mbrshp_gbdfacets_cmc_mctr_cd_trans_rjct (
`id` string,
  `load_ingstn_id` string,
  `load_dt` string)                                                               
   ROW FORMAT DELIMITED
  FIELDS TERMINATED BY ','
  STORED AS TEXTFILE;
  
  ======================================

####################################################################
#    Mongo connection details for Hive to mongo jobs
#
########################DEV_ENV###########################################
#host_url="mongodb://srcdpdsrw:%40nthemDPdsrw@va33dlvmdb001.wellpoint.com:37043/PDS?authSource=PDS"
#mongodatabase="PDS"
#job_config="hivetomongo_job_config"
#hive_metastore_url="thrift://bddvts2r7mn3.wellpoint.com:9083"
#hive.member.db.audit.table="db.hivetomongo_audit_tbl"
########################DEV_ENV###########################################


########################SIT_ENV###########################################
host_url="mongodb://srcdpdrrz:%40nthemDPdrrz@va33tlvmdb001.wellpoint.com:37043/PDR?authSource=PDR"
mongodatabase="PDR"
job_config="hivetomongo_job_config"
hive_metastore_url="thrift://bddvts2r7mn3.wellpoint.com:9083"
hive.member.db.audit.table="ts_bdfpdrxph_gbd_r000_wh.hivetomongo_audit_tbl"
########################DEV_ENV###########################################


########################PREPROD_ENV###########################################
#host_url="mongodb://srcdpdrrw:%40nthemDPdrrw@va10tpvmdb001.wellpoint.com:37043, va10tpvmdb002.wellpoint.com:37043, #va33tpvmdb006.wellpoint.com:37043, va33tpvmdb005.wellpoint.com:37043, mom9tpvmdb001.wellpoint.com:37043/PDR?replicaSet=adsDV01&authSource=PDR"
#mongodatabase="PDR"
#job_config="hivetomongo_job_config"
#
#hive.member.db.audit.table="ts_bdfpdrxph_gbd_r000_wh.hivetomongo_audit_tbl"hive_metastore_url="thrift://bddvts2r7mn3.wellpoint.com:9083"
########################TEST_ENV###########################################


########################PROD_ENV###########################################
#host_url="mongodb://<user>:<pwd>@va10ppvmdb004.wellpoint.com:37043,va10ppvmdb005.wellpoint.com:37043,va33ppvmdb001.wellpoint.com:37043,va33ppvmdb002.wellpoint.com:37043,mom9ppvmdb001.wellpoint.com:37043/PDR?replicaSet=adsPR01&authSource=PDR" 
#mongodatabase="PDR"
#job_config="hivetomongo_job_config"
#hive.member.db.audit.table="pr_bdfpdrxph_gbd_prd_wh.hivetomongo_audit_tbl"
########################PROD_ENV########################################### 


================================

kerberos_ticket_autogen.sh

#!/bin/bash

#Get ID Principal
ID=`whoami`
HOST=`adquery user -C ${ID} | cut -d"/" -f1`
PRINCIPAL="${ID}@${HOST^^}"

echo "Working on principal:${PRINCIPAL} and id:${ID}"

KEYTAB_LOCATION="/etc/keytabs/${ID,,}.keytab"
#Check if keytab file is located at /etc or home directory
if [ ! -e ${KEYTAB_LOCATION} ];then
        KEYTAB_LOCATION="/home/${ID,,}/${ID,,}.keytab"
        if [ ! -e ${KEYTAB_location} ];then
                echo "ERROR: Keytab file for user:${ID} does not exist, exit."
                exit 3
        fi
fi

echo "Keytab file is located at:${KEYTAB_LOCATION}"

echo `kinit ${PRINCIPAL} -kt ${KEYTAB_LOCATION} -V`

======================================================

hive2mongo_load_process.sh


#!/bin/sh

# Date           Auth           Ver#     Modified By(Name)                History
# ----------    -----        -----------------------------               ---------------------------------------------
# 2018/June-18  Rehman Shaik         1     Initial Version               script to invoke Hive2Mongo spark-submit job
#====================================================================================================================================================
source ~/.bash_profile

export JOBNAME=$1
export CONFIG_PATH=$2
export HIST_LOAD=$3

export ENV=$HADOOP_ENV
export VER=$RELEASE_VER
SUBJECT_AREA="SPARK-SUBMIT"
PROP_FILE="application.properties"

echo $LOG_FILE_PATH
echo $PROP_FILE_PATH
echo $HDFS_PATH

#source ~/${ENV}/app/ve2/bdf/appz/pdrx/phi/no_gbd/${VER}/etl/script/pdr-hive-to-mongo/kerberos_ticket_autogen.sh

LOG_FILE_PATH=/${ENV}/app/ve2/bdf/appz/pdrx/phi/no_gbd/${VER}/etl/logs/hive2mongo
PROP_FILE_PATH=/${ENV}/app/ve2/bdf/appz/pdrx/phi/no_gbd/${VER}/etl/config/pdr-hive-to-mongo
HDFS_PATH=/${ENV}/hdfsapp/ve2/bdf/appz/pdrx/phi/no_gbd/${VER}/etl/config/

if [ ! -d "$LOG_FILE_PATH" ]; then
  # for $LOG_DIRECTORY doesn't exist.
  mkdir -p $LOG_FILE_PATH
fi

if [ ! -d "$PROP_FILE_PATH" ]; then
  # for $PROP_DIRECTORY doesn't exist.
  mkdir -p $PROP_FILE_PATH
fi

if [ ! -d "$HDFS_PATH" ]; then
  # for $HDFS_DIRECTORY doesn't exist.
  hdfs dfs -mkdir $HDFS_PATH
  hdfs dfs -put ${PROP_FILE_PATH}/${PROP_FILE} ${HDFS_PATH}
fi

now=$(date +"%Y%m%d%H%M%S")
echo $now


echo $JOBNAME
echo ${CONFIG_PATH}
echo ${HIST_LOAD}
echo ${ENV}
echo ${VER}

#Creating log file

exec 1> ${LOG_FILE_PATH}/hive2mongo_${JOBNAME}_$(date +"%Y%m%d_%H%M%S").log 2>&1

if [[ $# -eq 3 && ${HIST_LOAD} -eq hist ]]; then

        echo "Historical load in progress..."

        spark2-submit --verbose --class com.org.abc.HiveToMongo --master yarn --deploy-mode cluster  --driver-memory 8G  --executor-memory 20G --executor-cores 4 --num-executors 10 --conf spark.driver.maxResultSize=2g --conf spark.network.timeout=600 --files /etc/hive/conf/hive-site.xml /${ENV}/app/ve2/bdf/appz/pdrx/phi/no_gbd/${VER}/etl/bin/HiveToMongo-0.0.1-SNAPSHOT.jar $JOBNAME ${CONFIG_PATH} ${HIST_LOAD}


      if [[ $? -eq 0 ]];then
         echo "Historical load completed sucessfully!!!"
         exit 0
      else
       echo "Historical load failed!!!"
         exit 1
      fi

elif [[ $# -gt 1 && ${HIST_LOAD} != "hist" ]]; then

        echo "Incremental load in progress..."

        spark2-submit --verbose --class com.org.abc.HiveToMongo --master yarn --deploy-mode cluster  --driver-memory 8G  --executor-memory 20G --executor-cores 4 --num-executors 10 --conf spark.driver.maxResultSize=2g --conf spark.network.timeout=600 --files /etc/hive/conf/hive-site.xml /${ENV}/app/ve2/bdf/appz/pdrx/phi/no_gbd/${VER}/etl/bin/HiveToMongo-0.0.1-SNAPSHOT.jar $JOBNAME ${CONFIG_PATH} ${HIST_LOAD}


      if [[ $? -eq 0 ]];then
         echo "Incremental load completed sucessfully!!!"
         exit 0
      else
       echo "Incremental load failed!!!"
         exit 1
      fi

else
echo "Insufficient arguments..."
  exit 1
fi

=======================================================

{"_id":"cmc_cspi_cs_plan_job","job_name":"cmc_cspi_cs_plan_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_cspi_cs_plan","hive_query":"select * from ( select concat( grgr_ck,',', cscs_id,',', cspd_cat,',', cspi_id,',', cspi_eff_dt) as `_id`, grgr_ck as grgrck, cscs_id as cscsid, cspd_cat as cspdcat, cspi_id as cspiid, cspi_eff_dt as cspieffdt,cspi_term_dt as cspitermdt,pdpd_id as pdpdid,cspi_sel_ind as cspiselind,cspi_fi as cspifi,cspi_guar_dt as cspiguardt,cspi_guar_per_mos as cspiguarpermos,cspi_guar_ind as cspiguarind,pmar_pfx as pmarpfx,wmds_seq_no as wmdsseqno,cspi_open_beg_mmdd as cspiopenbegmmdd,cspi_open_end_mmdd as cspiopenendmmdd,gpai_id as gpaiid,cspi_its_prefix as cspiitsprefix,cspi_age_calc_meth as cspiagecalcmeth,cspi_card_stock as cspicardstock,cspi_mctr_ctyp as cspimctrctyp,cspi_hedis_cebreak as cspihediscebreak,cspi_hedis_days as cspihedisdays,cspi_pdpd_beg_mmdd as cspipdpdbegmmdd,cspi_pdpd_co_mnth as cspipdpdcomnth,nwst_pfx as nwstpfx,cvst_pfx as cvstpfx,hsai_id as hsaiid,cspi_postpone_ind as cspipostponeind,grdc_pfx as grdcpfx,uted_pfx as utedpfx,vbbr_id as vbbrid,svbl_id as svblid,cspi_lock_token as cspilocktoken,atxr_source_id as atxrsourceid,sys_last_upd_dtm as syslastupddtm,sys_usus_id as sysususid,sys_dbuser_id as sysdbuserid,cspi_sec_plan_cd_nvl as cspisecplancdnvl,audit_updt_ts as auditupdtts,audit_create_dt as auditcreatedt,audit_job_ctrl_id as auditjobctrlid,src_sys_id as srcsysid,tran_type as trantype,tran_period as tranperiod,pk_hash_key as pkhashkey,bdf_load_log_key as bdfloadlogkey,bdf_sor_cd as bdfsorcd,guid,load_dtm as loaddtm,trnsctn_cd as trnsctncd,bdf_lob_cd as bdflobcd,bdf_scrty_lvl_cd as bdfscrtylvlcd,bdf_extrnl_load_cd as bdfextrnlloadcd, load_ingstn_id as loadingstnid, row_number() over(partition by grgr_ck,cscs_id,cspd_cat,cspi_id,cspi_eff_dt order by load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_cspi_cs_plan where grgr_ck is not null and cscs_id is not null and cspi_id is not null and cspd_cat is not null and cspi_eff_dt is not null ","collection_name":"cmc_cspi_cs_plan","database":"PDR"}
{"_id":"cmc_grgr_group_job","job_name":"cmc_grgr_group_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_grgr_group","hive_query":"select *  from ( select  grgr_ck as `_id`,  grgr_ck as grgrck, cici_id as ciciid, grgr_id as grgrid, pagr_ck as pagrck, grgr_name as grgrname, grgr_addr1 as grgraddr1, grgr_addr2 as grgraddr2, grgr_addr3 as grgraddr3, grgr_city as grgrcity, grgr_state as grgrstate, grgr_zip as grgrzip, grgr_county as grgrcounty, grgr_ctry_cd as grgrctrycd, grgr_phone as grgrphone, grgr_phone_ext as grgrphoneext, grgr_fax as grgrfax, grgr_fax_ext as grgrfaxext, grgr_email as grgremail, grgr_mctr_type as grgrmctrtype, grgr_mctr_vip as grgrmctrvip, mcar_area_id as mcarareaid, cscs_id as cscsid, grgr_sts as grgrsts, grgr_orig_eff_dt as grgrorigeffdt, grgr_term_dt as grgrtermdt, grgr_mctr_trsn as grgrmctrtrsn, excd_id as excdid, grgr_rnst_dt as grgrrnstdt, grgr_conv_dt as grgrconvdt, grgr_renew_mmdd as grgrrenewmmdd, grgr_prev_annv_dt as grgrprevannvdt, grgr_curr_annv_dt as grgrcurrannvdt, grgr_next_annv_dt as grgrnextannvdt, grgr_mctr_ptyp as grgrmctrptyp, grgr_undw_usus_id as grgrundwususid, grgr_cap_ind as grgrcapind, grgr_last_cap_dt as grgrlastcapdt, grgr_cap_bat_sts as grgrcapbatsts, grgr_bill_level as grgrbilllevel, grgr_lmt_adj_mos as grgrlmtadjmos, grgr_bl_conv_dt as grgrblconvdt, grgr_name_xlow as grgrnamexlow, grgr_city_xlow as grgrcityxlow, grgr_mctr_lang as grgrmctrlang, grgr_extn_addr_ind as grgrextnaddrind, wmds_seq_no as wmdsseqno, grgr_total_empl as grgrtotalempl, grgr_total_elig as grgrtotalelig, grgr_total_contr as grgrtotalcontr, grgr_pol_no as grgrpolno, crcy_id as crcyid, grgr_ein as grgrein, grgr_eris_mmdd as grgrerismmdd, grgr_recd_dt as grgrrecddt, grgr_den_cht_ind as grgrdenchtind, grgr_cap_conv_dt as grgrcapconvdt, grgr_runout_dt as grgrrunoutdt, grgr_runout_excd as grgrrunoutexcd, grgr_trans_accept as grgrtransaccept, grgr_its_code as grgritscode, grgr_autonum_ind as grgrautonumind, grgr_cont_eff_dt as grgrconteffdt, grgr_term_prem_mos as grgrtermpremmos, grgr_rnst_type as grgrrnsttype, grgr_rnst_val as grgrrnstval, grgr_lock_token as grgrlocktoken, atxr_source_id as atxrsourceid, sys_last_upd_dtm as syslastupddtm, sys_usus_id as sysususid, sys_dbuser_id as sysdbuserid, audit_updt_ts as auditupdtts, audit_create_dt as auditcreatedt, audit_job_ctrl_id as auditjobctrlid, src_sys_id as srcsysid, tran_type as trantype, tran_period as tranperiod, pk_hash_key as pkhashkey, bdf_load_log_key as bdfloadlogkey, bdf_sor_cd as bdfsorcd, guid, load_dtm as loaddtm, trnsctn_cd as trnsctncd, bdf_lob_cd as bdflobcd, bdf_scrty_lvl_cd as bdfscrtylvlcd, bdf_extrnl_load_cd as bdfextrnlloadcd,  load_ingstn_id as loadingstnid, row_number() over(partition by grgr_ck order by load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_grgr_group where grgr_ck is not null ","collection_name":"cmc_grgr_group","database":"PDR"}
{"_id":"cmc_mctr_cd_trans_job","job_name":"cmc_mctr_cd_trans_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_mctr_cd_trans ","hive_query":"select *  from ( select concat( mctr_entity, ',',  mctr_type, ',',  mctr_value) as `_id`,  mctr_entity as mctrentity,  mctr_type as mctrtype,  mctr_value as mctrvalue, mctr_desc as mctrdesc, mctr_filter as mctrfilter, mctr_value_size as mctrvaluesize, mctr_sort as mctrsort, mctr_lock_token as mctrlocktoken, atxr_source_id as atxrsourceid, sys_last_upd_dtm as syslastupddtm, sys_usus_id as sysususid, sys_dbuser_id as sysdbuserid, audit_updt_ts as auditupdtts, audit_create_dt as auditcreatedt, audit_job_ctrl_id as auditjobctrlid, src_sys_id as srcsysid, tran_type as trantype, tran_period as tranperiod,pk_hash_key as pkhashkey, bdf_load_log_key as bdfloadlogkey, bdf_sor_cd as bdfsorcd, guid, load_dtm as loaddtm, trnsctn_cd as trnsctncd,bdf_lob_cd as bdflobcd, bdf_scrty_lvl_cd as bdfscrtylvlcd,  load_ingstn_id as loadingstnid, row_number() over(partition by mctr_entity, mctr_type, mctr_value  order by load_ingstn_id desc ) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_mctr_cd_trans where mctr_entity is not null and mctr_type is not null and mctr_value is not null ","collection_name":"cmc_mctr_cd_trans","database":"PDR"}
{"_id":"cmc_memd_mecr_detl_job","job_name":"cmc_memd_mecr_detl_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_memd_mecr_detl","hive_query":"select *  from ( select concat( meme_ck, ',',  memd_event_cd, ',',  memd_hcfa_eff_dt) as `_id`,  meme_ck as memeck,  memd_event_cd as memdeventcd,  memd_hcfa_eff_dt as memdhcfaeffdt, grgr_ck as grgrck, memd_hcfa_term_dt as memdhcfatermdt, memd_input_dt as memdinputdt , memd_event_eff_dt as memdeventeffdt, memd_event_term_dt as memdeventtermdt, memd_mctr_mcst as memdmctrmcst, memd_mctr_mcct as memdmctrmcct, meme_hicn as memehicn, bgbg_ck as bgbgck, mrac_cat as mraccat, memd_ra_prta_fctr as memdraprtafctr, memd_ra_prtb_fctr as memdraprtbfctr, memd_sig_dt as memdsigdt, memd_elect_type as memdelecttype, memd_mctr_pbp as memdmctrpbp , memd_segment_id as memdsegmentid, memd_ra_prtd_fctr as memdraprtdfctr, memd_ra_fctr_type as memdrafctrtype, memd_prem_wh_opt as memdpremwhopt, memd_prtc_prem as memdprtcprem, memd_prtd_prem as memdprtdprem, memd_prior_com_ovr as memdpriorcomovr, memd_enrl_source as memdenrlsource, memd_uncov_mos as memduncovmos, memd_rx_id as memdrxid, memd_mctr_rx_group as memdmctrrxgroup, memd_mctr_rxbin as memdmctrrxbin, memd_mctr_rxpcn as memdmctrrxpcn, memd_cob_ind as memdcobind, memd_cob_rx_id as memdcobrxid , memd_cob_rx_group as memdcobrxgroup, memd_cob_rxbin as memdcobrxbin, memd_cob_rxpcn as memdcobrxpcn, memd_partd_sbsdy as memdpartdsbsdy, memd_copay_cat as memdcopaycat, memd_lics_sbsdy as memdlicssbsdy, memd_late_penalty as memdlatepenalty, memd_late_waiv_amt as memdlatewaivamt, memd_late_sbsdy as memdlatesbsdy, memd_msp_cd as memdmspcd, memd_rad_fctr_type as memdradfctrtype, memd_lock_token as memdlocktoken, atxr_source_id as atxrsourceid, audit_updt_ts as auditupdtts , audit_create_dt as auditcreatedt, audit_job_ctrl_id as auditjobctrlid, src_sys_id as srcsysid, tran_type as trantype, tran_period as tranperiod, pk_hash_key as pkhashkey, bdf_load_log_key as bdfloadlogkey, bdf_sor_cd as bdfsorcd, guid, load_dtm as loaddtm, trnsctn_cd as trnsctncd,bdf_lob_cd as bdflobcd, bdf_scrty_lvl_cd as bdfscrtylvlcd, bdf_extrnl_load_cd as bdfextrnlloadcd, load_ingstn_id as loadingstnid, row_number() over(partition by meme_ck,memd_event_cd,memd_hcfa_eff_dt order by load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_memd_mecr_detl where meme_ck is not null and memd_event_cd is not null and memd_hcfa_eff_dt is not null","collection_name":"cmc_memd_mecr_detl","database":"PDR"}
{"_id":"cmc_meme_member_job","job_name":"cmc_meme_member_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_meme_member","hive_query":"select *  from ( select  meme_ck as `_id`,  meme_ck as  `memeck`, grgr_ck as `grgrck`, sbsb_ck as `sbsbck`, meme_sfx as `memesfx`, meme_rel as `memerel`, meme_id_name as `memeidname`, meme_last_name as `memelastname`, meme_first_name as `memefirstname`, meme_mid_init as `mememidinit`, meme_title as `memetitle`, meme_orig_eff_dt as `memeorigeffdt`, meme_ssn as `memessn`, meme_sex as `memesex`, meme_birth_dt as `memebirthdt`, meme_wrk_phone as `memewrkphone`, meme_wrk_phone_ext as `memewrkphoneext`, meme_mctr_sts as `mememctrsts`, meme_mctr_lang as `mememctrlang`, meme_record_no as `memerecordno`, meme_late_enr_ind as `memelateenrind`, meme_marital_status as `mememaritalstatus`, meme_hicn as `memehicn`, meme_medcd_no as `mememedcdno`, meme_fam_link_id as `memefamlinkid`, sbad_type_home as `sbadtypehome`, sbad_type_mail as `sbadtypemail`, sbad_type_work as `sbadtypework`, meme_last_name_xlow as `memelastnamexlow`, meme_ccc_start_dt as `memecccstartdt`, meme_ccc_end_dt as `memecccenddt`, meme_prex_eff_dt as `memeprexeffdt`, meme_prx_cred_days as `memeprxcreddays`, meme_exc_cred_days as `memeexccreddays`, meme_mctr_atyp as `mememctratyp`, meme_elig_dt as `memeeligdt`, meme_qualify_dt as `memequalifydt`, meme_new_sig_dt as `memenewsigdt`, meme_prbl_ind as `memeprblind`, meme_prbl_eff_dt as `memeprbleffdt`, meme_eoi_term_dt as `memeeoitermdt`, meme_prex_term_dt as `memeprextermdt`, meme_prex_limit1 as `memeprexlimit1`, meme_prex_limit2 as `memeprexlimit2`, meme_prex_limit3 as `memeprexlimit3`, mcrl_meme_crel_cd as `mcrlmemecrelcd`, meme_hist_link_id as `memehistlinkid`, meme_cell_phone as `memecellphone`, meme_health_id as `memehealthid`, meme_lock_token as `memelocktoken`, atxr_source_id as `atxrsourceid`, sys_last_upd_dtm as `syslastupddtm`, sys_usus_id as `sysususid`, sys_dbuser_id as `sysdbuserid`, audit_updt_ts as `auditupdtts`, audit_create_dt as `auditcreatedt`, audit_job_ctrl_id as `auditjobctrlid`, src_sys_id as `srcsysid`, tran_type as `trantype`, tran_period as `tranperiod`, pk_hash_key as `pkhashkey`, bdf_load_log_key as `bdfloadlogkey`, bdf_sor_cd as `bdfsorcd`, guid as `guid`, load_dtm as `loaddtm`, trnsctn_cd as `trnsctncd`, bdf_lob_cd as `bdflobcd`, bdf_scrty_lvl_cd as `bdfscrtylvlcd`, bdf_extrnl_load_cd as `bdfextrnlloadcd`, load_ingstn_id as `loadingstnid`, row_number() over(partition by meme_ck order by load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_meme_member where meme_ck is not null ","collection_name":"cmc_meme_member","database":"PDR"}
{"_id":"cmc_mepe_prcs_elig_job","job_name":"cmc_mepe_prcs_elig_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_mepe_prcs_elig","hive_query":"select *  from ( select concat( meme_ck, ',',  cspd_cat, ',',  mepe_eff_dt) as `_id`,  meme_ck as memeck,  cspd_cat as cspdcat,  mepe_eff_dt as mepeeffdt, mepe_term_dt as mepetermdt, mepe_create_dtm as mepecreatedtm, cscs_id as cscsid, grgr_ck as grgrck, sgsg_ck as sgsgck, cspi_id as cspiid, pdpd_id as pdpdid, mepe_elig_ind as mepeeligind, excd_id as excdid, mepe_mctr_rsn as mepemctrrsn, mepe_sys_inel_cd as mepesysinelcd, mepe_fi as mepefi, mepe_elig_ovr_ind as mepeeligovrind, mepe_has_medx_ind as mepehasmedxind, mepe_has_warn_cd as mepehaswarncd, mepe_prcs_sts as mepeprcssts, mepe_source as mepesource, mepe_plan_entry_dt as mepeplanentrydt, mepe_lock_token as mepelocktoken, audit_updt_ts as auditupdtts, audit_create_dt as auditcreatedt, audit_job_ctrl_id as auditjobctrlid, src_sys_id as srcsysid, tran_type as trantype, tran_period as tranperiod,  pk_hash_key as pkhashkey, bdf_load_log_key as bdfloadlogkey, bdf_sor_cd as bdfsorcd, guid, load_dtm as loaddtm, trnsctn_cd as trnsctncd, bdf_lob_cd as bdflobcd, bdf_scrty_lvl_cd as bdfscrtylvlcd, bdf_extrnl_load_cd as bdfextrnlloadcd, load_ingstn_id as loadingstnid, row_number() over(partition by meme_ck,cspd_cat,mepe_eff_dt order by load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_mepe_prcs_elig where meme_ck is not null and cspd_cat is not null and mepe_eff_dt is not null ","collection_name":"cmc_mepe_prcs_elig","database":"PDR"}
{"_id":"cmc_mepr_prim_prov_job","job_name":"cmc_mepr_prim_prov_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_mepr_prim_prov","hive_query":"select * from ( select concat( meme_ck, ',',  mepr_pcp_type, ',',  mepr_eff_dt) as `_id`, meme_ck as memeck , mepr_pcp_type as meprpcptype , mepr_eff_dt as mepreffdt , mepr_term_dt as meprtermdt , mepr_mctr_trsn as meprmctrtrsn , mepr_mctr_orsn as meprmctrorsn , mepr_mctr_ersn as meprmctrersn , grgr_ck as grgrck , prpr_id as prprid , mepr_source as meprsource , mepr_demgrphc_ind as meprdemgrphcind , mepr_cr_eff_dt as meprcreffdt , mepr_cr_term_dt as meprcrtermdt , mepr_cap_rel_ent as meprcaprelent , pdpd_cap_ret_mos as pdpdcapretmos , mepr_lock_token as meprlocktoken , atxr_source_id as atxrsourceid , sys_last_upd_dtm as syslastupddtm , sys_usus_id as sysususid , sys_dbuser_id as sysdbuserid , audit_updt_ts as auditupdtts , audit_create_dt as auditcreatedt , audit_job_ctrl_id as auditjobctrlid , src_sys_id as srcsysid , tran_type as trantype , tran_period as tranperiod , pk_hash_key as pkhashkey , bdf_load_log_key as bdfloadlogkey , bdf_sor_cd as bdfsorcd , guid as guid , load_dtm as loaddtm , trnsctn_cd as trnsctncd , bdf_lob_cd as bdflobcd , bdf_scrty_lvl_cd as bdfscrtylvlcd , bdf_extrnl_load_cd as bdfextrnlloadcd , load_ingstn_id as loadingstnid, row_number() over(partition by meme_ck,mepr_pcp_type,mepr_eff_dt order by load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_mepr_prim_prov where meme_ck is not null and mepr_pcp_type is not null and mepr_eff_dt is not null ","collection_name":"cmc_mepr_prim_prov","database":"PDR"}
{"_id":"cmc_pdpd_product_job","job_name":"cmc_pdpd_product_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_pdpd_product","hive_query":"select * from ( select concat( pdpd_id,',',  pdpd_eff_dt) as `_id`, pdpd_id as pdpdid, pdpd_eff_dt as pdpdeffdt, pdpd_term_dt as pdpdtermdt, pdpd_risk_ind as pdpdriskind, lobd_id as lobdid, lobd_alt_risk_id as lobdaltriskid, pdpd_acc_sfx as pdpdaccsfx, pdpd_opts as pdpdopts, pdpd_cap_pop_lvl as pdpdcappoplvl, pdpd_cap_ret_mos as pdpdcapretmos, pdpd_mctr_ccat as pdpdmctrccat, pdpd_lock_token as pdpdlocktoken, atxr_source_id as atxrsourceid, sys_last_upd_dtm as syslastupddtm, sys_usus_id as sysususid, sys_dbuser_id as sysdbuserid, pdpd_acc_shdw_sfx_nvl as pdpdaccshdwsfxnvl, audit_updt_ts as auditupdtts, audit_create_dt as auditcreatedt, audit_job_ctrl_id as auditjobctrlid, src_sys_id as srcsysid, tran_type as trantype, tran_period as tranperiod, pk_hash_key as pkhashkey, bdf_load_log_key as bdfloadlogkey, bdf_sor_cd as bdfsorcd, guid as guid, load_dtm as loaddtm, trnsctn_cd as trnsctncd, bdf_lob_cd as bdflobcd, bdf_scrty_lvl_cd as bdfscrtylvlcd, bdf_extrnl_load_cd as bdfextrnlloadcd, load_ingstn_id as loadingstnid, row_number() over(partition by pdpd_id,pdpd_eff_dt order by load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_pdpd_product where pdpd_id is not null and pdpd_eff_dt is not null ","collection_name":"cmc_pdpd_product","database":"PDR"}
{"_id":"cmc_plds_plan_desc_job","job_name":"cmc_plds_plan_desc_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_plds_plan_desc","hive_query":"select *  from ( select  cspi_id as `_id`,  cspi_id as cspiid, plds_desc as pldsdesc, plds_lock_token as pldslocktoken, atxr_source_id as atxrsourceid, sys_last_upd_dtm as syslastupddtm, sys_usus_id as sysususid, sys_dbuser_id as sysdbuserid, audit_updt_ts as auditupdtts, audit_create_dt as auditcreatedt, audit_job_ctrl_id as auditjobctrlid, src_sys_id as srcsysid, tran_type as trantype, tran_period as tranperiod, pk_hash_key as pkhashkey, bdf_load_log_key as bdfloadlogkey, bdf_sor_cd as bdfsorcd, guid, load_dtm as loaddtm, trnsctn_cd as trnsctncd,bdf_lob_cd as bdflobcd, bdf_scrty_lvl_cd as bdfscrtylvlcd, bdf_extrnl_load_cd as bdfextrnlloadcd, load_ingstn_id as loadingstnid, row_number() over(partition by cspi_id order by load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_plds_plan_desc where cspi_id is not null ","collection_name":"cmc_plds_plan_desc","database":"PDR"}
{"_id":"cmc_prad_address_job","job_name":"cmc_prad_address_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.clm_gbdfacets_cmc_prad_address ","hive_query":"select *  from (  select concat(prad_id,',',prad_type,',',prad_eff_dt) as `_id`, prad_id as pradid, prad_type as pradtype, prad_eff_dt as pradeffdt, prad_term_dt as pradtermdt, prad_addr1 as pradaddr1, prad_addr2 as pradaddr2, prad_addr3 as pradaddr3, prad_city as pradcity, prad_state as pradstate, prad_zip as pradzip, prad_county as pradcounty, prad_ctry_cd as pradctrycd, prad_phone as pradphone, prad_phone_ext as pradphoneext, prad_fax as pradfax, prad_fax_ext as pradfaxext, prad_email as prademail, prad_hd_ind as pradhdind, prad_practice_ind as pradpracticeind, prad_city_xlow as pradcityxlow, prad_type_mail as pradtypemail, prad_mctr_trsn as pradmctrtrsn, prad_directory_ind as praddirectoryind, prad_long as pradlong, prad_lat as pradlat, prad_geo_rtrn_cd as pradgeortrncd, prad_lock_token as pradlocktoken, atxr_source_id as atxrsourceid, sys_last_upd_dtm as syslastupddtm, sys_usus_id as sysususid, sys_dbuser_id as sysdbuserid, audit_updt_ts as auditupdtts, audit_create_dt as auditcreatedt, audit_job_ctrl_id as auditjobctrlid, src_sys_id as srcsysid, tran_type as trantype, tran_period as tranperiod, pk_hash_key as pkhashkey, bdf_load_log_key as bdfloadlogkey, bdf_sor_cd as bdfsorcd, guid as guid, load_dtm as loaddtm, trnsctn_cd as trnsctncd, bdf_lob_cd as bdflobcd, bdf_scrty_lvl_cd as bdfscrtylvlcd, bdf_extrnl_load_cd as bdfextrnlloadcd, load_ingstn_id as loadingstnid, row_number() over(partition by prad_id, prad_type, prad_eff_dt order by load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.clm_gbdfacets_cmc_prad_address where prad_id is not null and prad_type is not null and prad_eff_dt is not null ","collection_name":"cmc_prad_address","database":"PDR"}
{"_id":"cmc_prcp_comm_prac_job","job_name":"cmc_prcp_comm_prac_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.prov_gbdfacets_cmc_prcp_comm_prac","hive_query":"select *  from ( select prcp_id as `_id`,prcp_id as prcpid,prcp_ssn as prcpssn ,prcp_last_name as prcplastname,prcp_first_name as prcpfirstname,prcp_mid_init as prcpmidinit,prcp_title as prcptitle,prcp_sex as prcpsex,prcp_birth_dt as prcpbirthdt,prcp_last_chan_dtm as prcplastchandtm,prcp_tier_no as prcptierno,prcp_last_name_xlow as prcplastnamexlow,prcp_mccy_ctry as prcpmccyctry,prcr_id as prcrid,prcp_mctr_lang as prcpmctrlang,prcp_extn_addr_ind as prcpextnaddrind,prcp_npi as prcpnpi,prcp_term_dt as prcptermdt,prcp_mctr_trsn as prcpmctrtrsn,prcp_lock_token as prcplocktoken,atxr_source_id as atxrsourceid,sys_last_upd_dtm as syslastupddtm,sys_usus_id as sysususid,sys_dbuser_id as sysdbuserid,audit_updt_ts as auditupdtts,audit_create_dt as auditcreatedt,audit_job_ctrl_id as auditjobctrlid,src_sys_id as srcsysid,tran_type as trantype,tran_period as tranperiod,pk_hash_key as pkhashkey,bdf_load_log_key as bdfloadlogkey,bdf_sor_cd as bdfsorcd,guid,load_dtm as loaddtm,trnsctn_cd as trnsctncd,bdf_lob_cd as bdflobcd,bdf_scrty_lvl_cd as bdfscrtylvlcd,bdf_extrnl_load_cd as bdfextrnlloadcd,load_ingstn_id as loadingstnid,row_number() over(partition by prcp_id order by load_ingstn_id desc ) as rnum from pr_bdfpdrxph_gbd_prd_wh.prov_gbdfacets_cmc_prcp_comm_prac where prcp_id is not null","collection_name":"cmc_prcp_comm_prac","database":"PDR"}
{"_id":"cmc_prpr_prov_job","job_name":"cmc_prpr_prov_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.clm_gbdfacets_cmc_prpr_prov","hive_query":"select *  from (  select  prpr_id as `_id`, prpr_id as prprid, prpr_entity as prprentity, prcr_id as prcrid, tpct_mctr_tcat as  tpctmctrtcat, prpr_pay_cl_meth as prprpayclmeth, prpr_mctr_type as prprmctrtype, prpr_mctr_prty as prprmctrprty, prcf_mctr_spec  as prcfmctrspec, prpr_name as prprname, prpr_npi as prprnpi, prcp_id as prcpid, prad_id as pradid, prad_type_check as pradtypecheck,  prad_type_prim as pradtypeprim, mctn_id as mctnid, prpr_sts as prprsts, prpr_mctr_rev as prprmctrrev, prpr_preauth_ind as prprpreauthind,  prpr_pay_hold_dt as prprpayholddt, prpr_opts as prpropts, prpr_cl_eft_ind as prprcleftind, prpr_cap_eft_ind as prprcapeftind, prpr_name_xlow  as prprnamexlow, prpr_last_chan_dtm as prprlastchandtm, prpr_mctr_lang as prprmctrlang, prpr_extn_addr_ind as prprextnaddrind, mcbr_ck as mcbrck,usus_id as ususid, crcy_id as crcyid, prpr_term_dt as prprtermdt, prpr_mctr_trsn as prprmctrtrsn, prpr_taxonomy_cd as prprtaxonomycd,  prpr_edi_dest_id as prpredidestid, prpr_edi_dest_qual as prpredidestqual, prpr_ra_dest_ind as prprradestind, prpr_clrnghouse_id as prprclrnghouseid,prpr_last_mcpa_dtm as prprlastmcpadtm, prpr_pr_red_cd as prprprredcd, prcf_mctr_spec2 as prcfmctrspec2, prpr_mctr_val1 as prprmctrval1,prpr_mctr_val2 as prprmctrval2, prpr_rmt_trans_cd as prprrmttranscd, prpr_rmt_del_name as prprrmtdelname, prpr_rmt_comm_no as prprrmtcommno, prpr_lock_token as prprlocktoken, atxr_source_id as atxrsourceid, sys_last_upd_dtm as syslastupddtm, sys_usus_id as sysususid, sys_dbuser_id as sysdbuserid, prpr_pa_ra_end_dt_nvl as prprparaenddtnvl, audit_updt_ts as auditupdtts, audit_create_dt as auditcreatedt,  audit_job_ctrl_id as auditjobctrlid, src_sys_id as srcsysid, tran_type as trantype, tran_period as tranperiod, pk_hash_key as pkhashkey, bdf_load_log_key as bdfloadlogkey, bdf_sor_cd as bdfsorcd, guid as guid, load_dtm as loaddtm, trnsctn_cd as trnsctncd, bdf_lob_cd as bdflobcd, bdf_scrty_lvl_cd as bdfscrtylvlcd, bdf_extrnl_load_cd as bdfextrnlloadcd, load_ingstn_id as loadingstnid,row_number() over(partition by prpr_id order by load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.clm_gbdfacets_cmc_prpr_prov where prpr_id is not null","collection_name":"cmc_prpr_prov","database":"PDR"}
{"_id":"cmc_sbad_addr_job","job_name":"cmc_sbad_addr_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_sbad_addr","hive_query":"select *  from ( select concat(sbsb_ck, ',', sbad_type) as `_id`, sbsb_ck as sbsbck, sbad_type as sbadtype, grgr_ck as grgrck, sbad_addr1 as sbadaddr1, sbad_addr2 as sbadaddr2, sbad_addr3 as sbadaddr3, sbad_city as sbadcity, sbad_state as sbadstate, sbad_zip as sbadzip, sbad_county as sbadcounty, sbad_ctry_cd as sbadctrycd, sbad_phone as sbadphone, sbad_phone_ext as sbadphoneext, sbad_fax as sbadfax, sbad_fax_ext as sbadfaxext, sbad_email as sbademail, sbad_city_xlow as sbadcityxlow, sbad_lock_token as sbadlocktoken, atxr_source_id as atxrsourceid, sys_last_upd_dtm as syslastupddtm, sys_usus_id as sysususid, sys_dbuser_id as sysdbuserid, audit_updt_ts as auditupdtts, audit_create_dt as auditcreatedt, audit_job_ctrl_id as auditjobctrlid, src_sys_id as srcsysid, tran_type as trantype, tran_period as tranperiod,pk_hash_key as pkhashkey, bdf_load_log_key as bdfloadlogkey, bdf_sor_cd as bdfsorcd, guid, load_dtm as loaddtm, trnsctn_cd as trnsctncd,bdf_lob_cd as bdflobcd, bdf_scrty_lvl_cd as bdfscrtylvlcd, bdf_extrnl_load_cd as bdfextrnlloadcd,load_ingstn_id as loadingstnid, row_number() over(partition by sbsb_ck, sbad_type order by load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_sbad_addr where sbsb_ck is not null and sbad_type is not null","collection_name":"cmc_sbad_addr","database":"PDR"}
{"_id":"cmc_sbsb_subsc_job","job_name":"cmc_sbsb_subsc_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_sbsb_subsc","hive_query":"select *  from ( select sbsb_ck as `_id`,  sbsb_ck as sbsbck, grgr_ck as grgrck, sbsb_id as sbsbid, sbsb_last_name as sbsblastname, sbsb_first_name as sbsbfirstname, sbsb_mid_init as sbsbmidinit, sbsb_title as sbsbtitle, sbsb_orig_eff_dt as sbsborigeffdt, sbsb_mctr_sts as sbsbmctrsts, sbsb_mctr_vip as sbsbmctrvip, sbsb_mctr_srsn as sbsbmctrsrsn, sbsb_prcs_sts as sbsbprcssts, sbsb_employ_id as sbsbemployid, sbsb_hire_dt as sbsbhiredt, sbsb_retire_dt as sbsbretiredt, sbsb_conv_dt as sbsbconvdt, sbsb_fi as sbsbfi, sbsb_pay_cl_meth as sbsbpayclmeth, sbsb_eft_ind as sbsbeftind, sbad_type_home as sbadtypehome, sbad_type_mail as sbadtypemail, sbad_type_work as sbadtypework, sbsb_last_name_xlow as sbsblastnamexlow, mcbr_ck as mcbrck, sbsb_sig_dt as sbsbsigdt, sbsb_recd_dt as sbsbrecddt, sbsb_pay_fsac_meth as sbsbpayfsacmeth, sbsb_lock_token as sbsblocktoken, atxr_source_id as atxrsourceid, sys_last_upd_dtm as syslastupddtm, sys_usus_id as sysususid, sys_dbuser_id as sysdbuserid, sbsb_mlr_eft_ind_nvl as sbsbmlreftindnvl, audit_updt_ts as auditupdtts, audit_create_dt as auditcreatedt, audit_job_ctrl_id as auditjobctrlid, src_sys_id as srcsysid, tran_type as trantype, tran_period as tranperiod, pk_hash_key as pkhashkey, bdf_load_log_key as bdfloadlogkey, bdf_sor_cd as bdfsorcd, guid, load_dtm as loaddtm, trnsctn_cd as trnsctncd,bdf_lob_cd as bdflobcd, bdf_scrty_lvl_cd as bdfscrtylvlcd, bdf_extrnl_load_cd as bdfextrnlloadcd, load_ingstn_id as loadingstnid, row_number() over(partition by sbsb_ck order by load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_cmc_sbsb_subsc where sbsb_ck is not null ","collection_name":"cmc_sbsb_subsc","database":"PDR"}
{"_id":"dbo_esi_client_plantype_job","job_name":"dbo_esi_client_plantype_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_esi_client_plantype","hive_query":"select * from ( select concat(grgr_id,',', cscs_id) as `_id`, grgr_id as grgrid, cscs_id as cscsid, plantype as plantype,bdf_lob_cd as bdflobcd, bdf_scrty_lvl_cd as bdfscrtylvlcd, bdf_extrnl_load_cd as bdfextrnlloadcd,guid,pk_hash_key as pkhashkey,trnsctn_cd as trnsctncd, bdf_sor_cd as bdfsorcd, bdf_load_log_key as bdfloadlogkey, load_dtm as loaddtm, load_ingstn_id as loadingstnid, row_number() over(partition by grgr_id,cscs_id order by load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_esi_client_plantype where grgr_id is not null and cscs_id is not null","collection_name":"dbo_esi_client_plantype","database":"PDR"}
{"_id":"esi_mcd_plandata_job","job_name":"esi_mcd_plandata_job","hive_maxquery":"select max(load_ingstn_id) from  pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_mcd_plandata","hive_query":"select * from ( select concat(grgr_id,',',cscs_id,',', cspi_id,',', pdpd_id) as `_id`,config_add_year as configaddyear,filename,grgr_id as grgrid,cscs_id as cscsid,cspi_id as cspiid,pdpd_id as pdpdid,clientplantype,clientcoveragecode,pharmacy_product_description as pharmacyproductdescription,rxgroupid,lastupdated, bdf_lob_cd as bdflobcd,bdf_scrty_lvl_cd as bdfscrtylvlcd,bdf_extrnl_load_cd as bdfextrnlloadcd,guid,pk_hash_key as pkhashkey,trnsctn_cd as trnsctncd,bdf_sor_cd as bdfsorcd,bdf_load_log_key as bdfloadlogkey, load_dtm as loaddtm,load_ingstn_id as loadingstnid ,row_number() over(partition by grgr_id, cscs_id, cspi_id, pdpd_id order by load_ingstn_id desc ) as rnum  from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_mcd_plandata where grgr_id is not null and cscs_id is not null and cspi_id is not null and pdpd_id is not null ","collection_name":"esi_mcd_plandata","database":"PDR"}
{"_id":"esi_mcr_plandata_job","job_name":"esi_mcr_plandata_job","hive_maxquery":"select max(load_ingstn_id) from  pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_mcr_plandata","hive_query":"select * from ( select concat(grgr_id,',',cspi_id,',',pdpd_id) as `_id`,config_add_year as configaddyear,filename,grgr_id as grgrid,cspi_id as cspiid,pdpd_id as pdpdid,contractid,pbp,segment,clientplantype,clientcoveragecode,rxgroupid,lastupdated,bdf_lob_cd as bdflobcd,bdf_scrty_lvl_cd as bdfscrtylvlcd,bdf_extrnl_load_cd as bdfextrnlloadcd,guid,pk_hash_key as pkhashkey,trnsctn_cd as trnsctncd,bdf_sor_cd as bdfsorcd,bdf_load_log_key as bdfloadlogkey, load_dtm as loaddtm,load_ingstn_id as loadingstnid,row_number() over(partition by grgr_id, cspi_id, pdpd_id order by load_ingstn_id desc ) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_mcr_plandata where grgr_id is not null and cspi_id is not null and pdpd_id is not null ","collection_name":"esi_mcr_plandata","database":"PDR"}
{"_id":"esi_nj_partd_optout_job","job_name":"esi_nj_partd_optout_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_nj_partd_optout","hive_query":"select *  from ( select concat(meme_medcd_no,',',nj_pdpenrstartdate) as `_id`,grgr_id as grgrid,load_date as loaddate,meme_medcd_no as mememedcdno ,meme_hicn as memehicn,meme_last_name as memelastname,meme_first_name as memefirstname,nj_pdpenrstartdate as njpdpenrstartdate,nj_pdpenrenddate as njpdpenrenddate,nj_rdsstartdate as njrdsstartdate,nj_rdsenddate as njrdsenddate,njptdbase_createdatetime as njptdbasecreatedatetime, bdf_lob_cd as bdflobcd,bdf_scrty_lvl_cd as bdfscrtylvlcd,bdf_extrnl_load_cd as bdfextrnlloadcd,guid,pk_hash_key as pkhashkey,trnsctn_cd as trnsctncd,bdf_sor_cd as bdfsorcd,bdf_load_log_key as bdfloadlogkey, load_dtm as loaddtm,load_ingstn_id as loadingstnid,row_number() over(partition by meme_medcd_no, nj_pdpenrstartdate order by load_ingstn_id, nj_pdpenrstartdate desc ) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_nj_partd_optout where meme_medcd_no is not null and nj_pdpenrstartdate is not null ","collection_name":"esi_nj_partd_optout","database":"PDR"}
{"_id":"ooo_lookup_job","job_name":"ooo_lookup_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_nj_partd_optout","hive_query":"select *  from ( select concat(grgr_id,',',meme_medcd_no) as `_id`,grgr_id,meme_medcd_no as nj_ooo_medcd_no, load_ingstn_id as loadingstnid, row_number() over(partition by grgr_id,meme_medcd_no order by load_ingstn_id desc ) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_nj_partd_optout where grgr_id = 'NJMCD000' and grgr_id is not null and meme_medcd_no is not null","collection_name":"ooo_lookup","database":"PDR"}
{"_id":"pcp_lookup_job","job_name":"pcp_lookup_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.recon_mbrshp_gbdfacets_cmc_sbsb_subsc","hive_query":"select * from (select concat( m.meme_ck, s.sbsb_id,',',p.prpr_id,',',pcp.mepr_eff_dt,',',pcp.mepr_term_dt) as `_id`, m.meme_ck, p.prpr_id, p.prcf_mctr_spec,p.prpr_name,p.prpr_npi,p.prcr_id,p.mctn_id,p.prpr_entity,p.prpr_mctr_type, p.prpr_mctr_rev, s.sbsb_id, pcp.mepr_eff_dt, pcp.mepr_term_dt, case when p.prpr_entity in ('G','F') then '' when p.prpr_entity in ('P') then prac.prcp_mid_init end as middleinitial, case when p.prpr_entity in ('G','F') then '' when p.prpr_entity in ('P') then prac.prcp_first_name end as firstname, case when p.prpr_entity in ('G','F') then '' when p.prpr_entity in ('P') then prac.prcp_last_name end as lastname, case when p.prpr_entity in ('G','P') then p.prcf_mctr_spec when p.prpr_entity in ('F') then p.prpr_mctr_type end as prov_specialty_code, case when p.prpr_entity in ('G','P') then mctr_spec.mctr_desc when p.prpr_entity in ('F') then fac_mctr_type.mctr_desc end as prov_specialty_desc, s.load_ingstn_id as loadingstnid, row_number() over(partition by s.sbsb_id,p.prpr_id,pcp.mepr_eff_dt,pcp.mepr_term_dt order by s.load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.recon_mbrshp_gbdfacets_cmc_sbsb_subsc s join pr_bdfpdrxph_gbd_prd_wh.recon_mbrshp_gbdfacets_cmc_meme_member m on m.sbsb_ck = s.sbsb_ck join pr_bdfpdrxph_gbd_prd_wh.recon_mbrshp_gbdfacets_cmc_mepr_prim_prov pcp on pcp.meme_ck = m.meme_ck and pcp.mepr_pcp_type='MP' join pr_bdfpdrxph_gbd_prd_wh.recon_clm_gbdfacets_cmc_prpr_prov p on p.prpr_id = pcp.prpr_id left join pr_bdfpdrxph_gbd_prd_wh.recon_prov_gbdfacets_cmc_prcp_comm_prac prac on p.prcp_id = prac.prcp_id left join pr_bdfpdrxph_gbd_prd_wh.recon_mbrshp_gbdfacets_cmc_mctr_cd_trans fac_mctr_type on fac_mctr_type.mctr_value=p.prpr_mctr_type and fac_mctr_type.mctr_type='TYPE' and fac_mctr_type.mctr_entity='FAC' left join pr_bdfpdrxph_gbd_prd_wh.recon_mbrshp_gbdfacets_cmc_mctr_cd_trans mctr_spec on mctr_spec.mctr_value=p.prcf_mctr_spec and mctr_spec.mctr_type='SPEC' and mctr_spec.mctr_entity='PRAC' where CURRENT_DATE() between pcp.mepr_eff_dt and pcp.mepr_term_dt","collection_name":"pcp_lookup","database":"PDR"}
{"_id":"pcp_prov_prim_address_job","job_name":"pcp_prov_prim_address_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.recon_clm_gbdfacets_cmc_prad_address","hive_query":"select * from ( select concat( p.prpr_id,',',a.prad_term_dt,',',a.prad_type) as `_id`, p.prpr_id, a.prad_type, a.prad_addr1, a.prad_addr2, a.prad_addr3, a.prad_city,a.prad_state, a.prad_zip, a.prad_phone, a.prad_phone_ext, a.prad_email, a.prad_fax, a.prad_county, a.prad_term_dt, from_unixtime(unix_timestamp(current_date()), 'yyyyMMdd') as loadingstnid, row_number() over(partition by p.prpr_id,a.prad_term_dt,a.prad_type order by a.load_ingstn_id desc) as rnum from pr_bdfpdrxph_gbd_prd_wh.recon_clm_gbdfacets_cmc_prad_address a inner join pr_bdfpdrxph_gbd_prd_wh.recon_clm_gbdfacets_cmc_prpr_prov p on p.prad_id = a.prad_id where a.prad_type = 'PRI'","collection_name":"pcp_prov_prim_address","database":"PDR"}
{"_id":"rds_lookup_job","job_name":"rds_lookup_job","hive_maxquery":"select max(load_ingstn_id) from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_nj_partd_optout","hive_query":"select *  from (  select concat(nj_pdpenrstartdate,',',nj_pdpenrenddate,',',nj_rdsstartdate,',',nj_rdsenddate,',',grgr_id,',',meme_medcd_no) as `_id`, nj_pdpenrstartdate as nj_pdpenrstartdate, nj_pdpenrenddate as nj_pdpenrenddate, nj_rdsstartdate as nj_rdsstartdate, nj_rdsenddate as nj_rdsenddate, grgr_id as grgr_id, meme_medcd_no as nj_rds_medcd_no, load_ingstn_id as loadingstnid, row_number() over(partition by grgr_id,meme_medcd_no,nj_pdpenrstartdate,nj_pdpenrenddate,nj_rdsstartdate,nj_rdsenddate order by load_ingstn_id desc ) as rnum from pr_bdfpdrxph_gbd_prd_wh.mbrshp_gbdfacets_nj_partd_optout where grgr_id = 'NJMCD000' and  grgr_id is not null and meme_medcd_no is not null and nj_rdsstartdate is not null and (current_date between  nj_pdpenrstartdate and coalesce(cast(nj_pdpenrenddate as string), date_add(current_date,1)) or current_date() between nj_rdsstartdate and coalesce(cast(nj_rdsenddate as string), date_add(current_date,1)))","collection_name":"rds_lookup","database":"PDR"}

======================================
package com.org.abc

import org.apache.spark._
import org.apache.spark.sql._
import org.apache.spark.sql.Row
import org.apache.spark.sql.SQLContext
import org.apache.spark.sql.SparkSession

import com.mongodb.spark._
import com.mongodb.spark.MongoSpark
import com.mongodb.spark.config._
import com.mongodb.spark.config.ReadConfig
import com.mongodb.spark.config.WriteConfig
import com.mongodb.spark.sql._
import com.typesafe.config.ConfigFactory
import org.apache.spark.sql.functions._
import jodd.typeconverter.Convert
//import org.apache.hadoop.fs.FileSystem
//import org.apache.hadoop.fs.Path
import com.util.abc._
//import org.apache.spark.SparkConf
//import org.apache.spark.sql.hive.HiveContext
import org.apache.hadoop.io.compress.CompressionCodec
import org.apache.hadoop.fs.{ FileSystem, FileUtil, Path }
import org.apache.hadoop.conf.Configuration
import org.apache.spark.sql.hive.HiveContext
import java.sql.Date
import org.apache.spark.sql.functions.countDistinct
import java.io.{ InputStream, InputStreamReader }
import java.beans.Encoder

/**
 * @author Rehman Shaik
 * @version 1.0
 *
 * Hive to Mongo Ingestion Process, this class loads data from Hive Tables to Mongo Collections
 */

object HiveToMongo {
  def main(args: Array[String]): Unit = {

    val spark: SparkSession = getSparkContext()
    val sqlcontext = spark.sqlContext
    val sparkContext = spark.sparkContext

    val currentloaddate = DateUtil.getCurrentDate("yyyyMMdd")

    val mongoSqlContext = SQLContext.getOrCreate(sparkContext)
    import mongoSqlContext.implicits._

    val jobName = if (args.length > 0) args(0) else println("JobName Not Found" + System.exit(1))
    println("Printing JobName value => " + jobName)

    val configPath = if (args.length > 1) args(1) else println("configPath Not Found" + System.exit(1))
    val configPath1 = configPath.toString()
    println("Printing configPath1 => " + configPath1)

    val hdfs: FileSystem = FileSystem.get(spark.sparkContext.hadoopConfiguration)
    val appConfFile = hdfs.open(new Path(configPath1))
    println("Printing appConfFile => " + appConfFile)
    val appConfReader = new InputStreamReader(appConfFile)
    val appConf = ConfigFactory.parseReader(appConfReader)
    var mongohostUrl = appConf.getString("host_url")
    println("Printing mongohostUrl value => " + mongohostUrl)

    var mongodatabase = appConf.getString("mongodatabase")
    println("Printing mongohostUrl value => " + mongodatabase)

    var job_configuration = appConf.getString("job_config")
    println("Printing mongohostUrl value => " + job_configuration)

    var auditTable = appConf.getString("hive.member.db.audit.table")
    println("Printing auditTableName => " + auditTable)

    val load_start_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")

    val readConfig = ReadConfig(Map("uri" -> mongohostUrl, "mongodatabase" -> mongodatabase, "collection" -> job_configuration))

    var mongoConfig = MongoSpark.load(sparkContext, readConfig)
    //println("Printing mongoConfig value => " + mongoConfig)

    var mongoFilterConfig = mongoConfig.filter(doc => doc.getString("job_name") == jobName)
    println("printing mongoFilterConfig value => " + mongoFilterConfig)
    println(mongoFilterConfig.count)

    println("hive_query => " + mongoFilterConfig.first.getString("hive_query"))
    println("collection_name => " + mongoFilterConfig.first.getString("collection_name"))

    var sourceCollection = mongoFilterConfig.first.getString("collection_name")
    println("sourceCollection:" + sourceCollection)

    var maxDtQuery = mongoFilterConfig.first.getString("hive_maxquery")
    println("Printing maxDtQuery value => " + maxDtQuery)

    var sourceTableName = maxDtQuery.split("""\ """).last
    println("Printing sourceTableName value => " + sourceTableName)

    var maxLoadDt = sqlcontext.sql(maxDtQuery)
    println("Printing maxLoadDt value => " + maxLoadDt)

    var maxLoadIngestionDt: String = maxLoadDt.first().getString(0)
    println("Printing max LoadIngestionDt value => " + maxLoadIngestionDt)

    if (args.length > 2 && args(2).equals("hist")) {

      var histArgument: String = args(2)
      println("Printing histArgument value => " + histArgument)

      var histQry = mongoFilterConfig.first.getString("hive_query")
      println("Printing hiveQry value => " + histQry)

      var finalHistQry = histQry.concat(") tbl1 where tbl1.rnum = 1 and tbl1.loadingstnid is not null")

      var hiveDf = sqlcontext.sql(finalHistQry)
    //  println("Printing hiveDf value => " + hiveDf.show(5))

      var hiveCount: Int = hiveDf.count().intValue()
      println("Printing hiveCount value => " + hiveCount)

      var mongoCollection = mongoFilterConfig.first.getString("collection_name")
      var db = mongoFilterConfig.first().getString("database")

      println("mongo collection => " + mongoCollection)
      println("mongo mongodatabase => " + db)

      /*
				 * Writing dataset from hive to mongo collection using MongoSpark.save()
 				*/

      if (!mongoCollection.isEmpty()) {
        val writeConfig = WriteConfig(Map(
          "uri" -> mongohostUrl,
          "mongodatabase" -> db, "collection" -> mongoCollection))
        MongoSpark.save(hiveDf, writeConfig)
      } else {
        println("Collection is empty")
      }

      /*
				 * Reading Mongo collection
 				*/

      var readAudit = ReadConfig(Map("uri" -> mongohostUrl, "mongodatabase" -> db, "collection" -> mongoCollection))
      var mongoDf = mongoSqlContext.loadFromMongoDB(readAudit)
      //println("Printing the dataframe read " + mongoDf.show(10))

      var mongoCount: Int = mongoDf.count().intValue()
      println("Printing the mongo count " + mongoCount)

      /*
		  * As part of Audit process, record those Primary Kes:Ids in Reject Table which are not processed from Hive to Mongo during Historical load
		  */

      var hiveMongoDiff: Long = hiveCount - mongoCount
      println("Printing hiveMongoDiff value =>" + hiveMongoDiff)

      if (hiveMongoDiff > 0) {

        var hiveDfKey = hiveDf.select($"_id")

        println("Printing hiveDfKey " + hiveDfKey.show(10))

        var mongoDfKey = mongoDf.select($"_id")

        println("Printing mongoDfKey " + mongoDfKey.show(10))

        var rjctrecordsDF = hiveDfKey.except(mongoDfKey)

        rjctrecordsDF = rjctrecordsDF.withColumn("load_ingstn_id", lit(maxLoadIngestionDt)).withColumn("load_dt", lit(currentloaddate))
        //println("Printing rejectedrecords " + rjctrecordsDF.show())

        rjctrecordsDF = rjctrecordsDF.repartition(1)
        var rejectTable = sourceTableName.concat("_rjct")

        sqlcontext.setConf("hive.exec.dynamic.partition", "true")
        sqlcontext.setConf("hive.exec.dynamic.partition.mode", "nonstrict")
        rjctrecordsDF.write.mode(SaveMode.Overwrite).insertInto(rejectTable)

        /*
				 * Audit Table to track the total number of records unprocessed as part of Historical load from Hive to Mongo
 				*/

        var maxloadid = sqlcontext.sql(" select coalesce (max(btch_load_id), cast(0 as int)) from " + auditTable)
        println("Printing maxloadid value => " + maxloadid)
        var maxloadid1 = maxloadid.first().getInt(0)
        println("Printing maxloadid1 value => " + maxloadid1)
        var maxloadid2 = maxloadid1 + 1
        println("Printing maxloadid2 value => " + maxloadid2)

        val jobname: String = "hive2mongo"
        val jobsts: String = "Unprocessed Records"
        val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")

        sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxloadid2 + "','" + jobname + "','" + sourceTableName + "','" + db.concat(".") concat (mongoCollection) + "','" + load_start_dtm + "','" + load_end_dtm + "', ' " + hiveCount + " ' , ' " + mongoCount + " ' , ' " + hiveMongoDiff + " ' ,'" + jobsts + "'")
      } else {

        /*
				 * Audit Table to track the total number of records processed as part of Historical load from Hive to Mongo
 				*/

        var maxloadid = sqlcontext.sql(" select coalesce (max(btch_load_id), cast(0 as int)) from " + auditTable)
        println("Printing maxloadid value => " + maxloadid)
        var maxloadid1 = maxloadid.first().getInt(0)
        println("Printing maxloadid1 value => " + maxloadid1)
        var maxloadid2 = maxloadid1 + 1
        println("Printing maxloadid2 value => " + maxloadid2)

        val jobname: String = "hive2mongo"
        val jobsts: String = "Processed Records"
        val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")

        sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxloadid2 + "','" + jobname + "','" + sourceTableName + "','" + db.concat(".") concat (mongoCollection) + "','" + load_start_dtm + "','" + load_end_dtm + "', ' " + hiveCount + " ' , ' " + mongoCount + " ' , ' " + hiveMongoDiff + " ' ,'" + jobsts + "'")

      }
    } else {

        /*
				 * Incremental or Previous load process from Hive to Mongo
 				*/

      val loadIngestionDt = if (args.length > 2) args(2) else maxLoadIngestionDt
      println("Printing loadIngestionDt value => " + loadIngestionDt)

      var hiveQry = mongoFilterConfig.first.getString("hive_query")
      println("Printing hiveQry value => " + hiveQry)

      var hiveIncrDf = sqlcontext.sql(hiveQry.concat(" and load_ingstn_id=").concat("'").concat(loadIngestionDt).concat("') tbl1 where tbl1.rnum = 1 and tbl1.loadingstnid is not null"))
      //println("Printing hiveDf value => " + hiveIncrDf.show())

      var hiveCount: Int = hiveIncrDf.count().intValue()
      println("Printing hiveCount value => " + hiveCount)

      val mongoCollection = mongoFilterConfig.first.getString("collection_name")
      val db = mongoFilterConfig.first.getString("database")

        /*
				 * Writing dataset from hive to mongo collection using MongoSpark.save()
 				*/

      if (!mongoCollection.isEmpty()) {
        val writeConfig = WriteConfig(Map(
          "uri" -> mongohostUrl,
          "mongodatabase" -> db, "collection" -> mongoCollection))
        MongoSpark.save(hiveIncrDf, writeConfig)
      } else {
        println("Collection is empty")
      }

      println("mongo collection=> " + mongoCollection)
      println("mongo mongodatabase=> " + db)

      /*
	  	 * Reading Mongo collection
 			*/
      val readAudit = ReadConfig(Map("uri" -> mongohostUrl, "mongodatabase" -> db, "collection" -> mongoCollection))
      var dfAudit = mongoSqlContext.loadFromMongoDB(readAudit)
      //println("Printing the dataframe read " + dfAudit.show(10))

      var mongoIncrDf = dfAudit.filter($"loadingstnid".contains(loadIngestionDt))
      //println("Printing the mongo dataframe " + mongoIncrDf)

      var mongoCount: Int = dfAudit.filter($"loadingstnid".contains(loadIngestionDt)).count().intValue()
      println("Printing the mongo count " + mongoCount)

      /*
		  * As part of Audit process, record those Primary Kes:Ids in Reject Table which are not processed from Hive to Mongo during Incremental load
		  */

      var hiveMongoDiff: Int = hiveCount - mongoCount
      println("Printing hiveMongoDiff value => " + hiveMongoDiff)

      if (hiveMongoDiff > 0) {

        var hiveincrDfKey = hiveIncrDf.select($"_id")
        var mongoIncrDfkey = mongoIncrDf.select($"_id")

        var rjctrecordsDF = hiveincrDfKey.except(mongoIncrDfkey)

        rjctrecordsDF = rjctrecordsDF.withColumn("load_ingstn_id", lit(maxLoadIngestionDt)).withColumn("load_dt", lit(currentloaddate))

        println("Printing rejectedrecords " + rjctrecordsDF.show())

        rjctrecordsDF = rjctrecordsDF.repartition(1)
        var rejectTable = sourceTableName.concat("_rjct")

        sqlcontext.setConf("spark.sql.parquet.compression.codec", "snappy")
        sqlcontext.setConf("hive.exec.dynamic.partition", "true")
        sqlcontext.setConf("hive.exec.dynamic.partition.mode", "nonstrict")
        rjctrecordsDF.write.mode(SaveMode.Overwrite).insertInto(rejectTable)

        /*
				 * Audit Table to track the total number of records unprocessed as part of Incremental load process
 				*/
        var maxloadid = sqlcontext.sql(" select coalesce (max(btch_load_id), cast(0 as int)) from " + auditTable)
        println("Printing maxloadid value => " + maxloadid)
        var maxloadid1 = maxloadid.first().getInt(0)
        println("Printing maxloadid1 value => " + maxloadid1)
        var maxloadid2 = maxloadid1 + 1
        println("Printing maxloadid2 value => " + maxloadid2)

        val jobname: String = "hive2mongo"
        val jobsts: String = "Unprocessed Records"
        val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")

        sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxloadid2 + "','" + jobname + "','" + sourceTableName + "','" + db.concat(".") concat (mongoCollection) + "','" + load_start_dtm + "','" + load_end_dtm + "', ' " + hiveCount + " ' , ' " + mongoCount + " ' , ' " + hiveMongoDiff + " ' ,'" + jobsts + "'")

      } else {

        /*
				 * Audit Table to track the total number of records processed as part of Incremental load process
 				*/

        var maxloadid = sqlcontext.sql(" select coalesce (max(btch_load_id), cast(0 as int)) from " + auditTable)
        println("Printing maxloadid value => " + maxloadid)
        var maxloadid1 = maxloadid.first().getInt(0)
        println("Printing maxloadid1 value => " + maxloadid1)
        var maxloadid2 = maxloadid1 + 1
        println("Printing maxloadid2 value => " + maxloadid2)

        val jobname: String = "hive2mongo"
        val jobsts: String = "Processed Records"
        val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")

        sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxloadid2 + "','" + jobname + "','" + sourceTableName + "','" + db.concat(".") concat (mongoCollection) + "','" + load_start_dtm + "','" + load_end_dtm + "', ' " + hiveCount + " ' , ' " + mongoCount + " ' , ' " + hiveMongoDiff + " ' ,'" + jobsts + "'")

      }

    }

  }

  /*
	  * Spark SqlContext Configuration
 	  */
  def getSparkContext(): SparkSession = {
    val spark = SparkSession.builder().enableHiveSupport()
      .master("yarn")
      .appName("LoadHiveToMongo")

      .getOrCreate()
    spark
  }

  object ReadHive {
    val sparkContext: SparkContext = new SparkContext()
  }

  def getHadoopConfiguration: Configuration = {
    ReadHive.sparkContext.hadoopConfiguration
  }

}  
   =====================================================   
	  
	  /*
 * Copyright (c) 2016, abc Inc. All rights reserved.
 * DO NOT ALTER OR REMOVE THIS FILE HEADER.
 *
 */
package com.util.abc

import org.joda.time.DateTime;
import org.joda.time.format.DateTimeFormat;
import org.joda.time.format.DateTimeFormatter;

/**
 * @author Rehman Shaik
 * @version 1.0
 *
 * Utility class for Date
 */

object DateUtil {

  /**
   * Returns the current data in the requested Date format
   */
  def getCurrentDate(format: String): String = {
    DateTimeFormat.forPattern(format).print(new DateTime());
  }

  def getPriorDateLookingBack(format: String, lookbackMonths: Int): String = {
    DateTimeFormat.forPattern(format).print(new DateTime().minusMonths(lookbackMonths));
  }

  def getHourOfDay(): Int = {
    new DateTime().hourOfDay().get
  }

}

=====================================================

<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>abc</groupId>
	<artifactId>HiveToMongo</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<name>HiveToMongo</name>
	<build>
		<sourceDirectory>src/main/scala</sourceDirectory>
		<testSourceDirectory>src/test/scala</testSourceDirectory>

		<plugins>
			<!-- mixed scala/java compile -->
			<plugin>
				<groupId>net.alchim31.maven</groupId>
				<artifactId>scala-maven-plugin</artifactId>
				<version>3.2.2</version>
				<executions>
					<execution>
						<id>compile</id>
						<goals>
							<goal>compile</goal>
						</goals>
						<phase>compile</phase>
					</execution>
					<execution>
						<id>test-compile</id>
						<goals>
							<goal>testCompile</goal>
						</goals>
						<phase>test-compile</phase>
					</execution>
					<execution>
						<phase>process-resources</phase>
						<goals>
							<goal>compile</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
			<plugin>
				<artifactId>maven-compiler-plugin</artifactId>
				<configuration>
					<source>1.8</source>
					<target>1.8</target>
				</configuration>
			</plugin>
			<!-- for fatjar -->
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-assembly-plugin</artifactId>
				<version>3.1.0</version>
				<configuration>
					<descriptorRefs>
						<descriptorRef>jar-with-dependencies</descriptorRef>
					</descriptorRefs>
					<finalName>HiveToMongo-0.0.1-SNAPSHOT</finalName>
					<appendAssemblyId>false</appendAssemblyId>
				</configuration>
				<executions>
					<execution>
						<id>assemble-all</id>
						<phase>package</phase>
						<goals>
							<goal>single</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-jar-plugin</artifactId>
				<configuration>
					<archive>
						<manifest>
							<addClasspath>true</addClasspath>
							<mainClass>fully.qualified.MainClass</mainClass>
						</manifest>
					</archive>
				</configuration>
			</plugin>
		</plugins>
	</build>
	<dependencies>
		<dependency>
			<groupId>org.apache.spark</groupId>
			<artifactId>spark-core_2.11</artifactId>
			<version>2.3.0</version>
			<scope>provided</scope>
		</dependency>
		<dependency>
			<groupId>org.apache.spark</groupId>
			<artifactId>spark-sql_2.11</artifactId>
			<version>2.3.0</version>
			<scope>provided</scope>
		</dependency>
		<dependency>
			<groupId>org.mongodb.spark</groupId>
			<artifactId>mongo-spark-connector_2.11</artifactId>
			<version>2.2.1</version>
		</dependency>
		<dependency>
			<groupId>org.apache.spark</groupId>
			<artifactId>spark-hive_2.11</artifactId>
			<version>2.3.0</version>
		</dependency>
		<dependency>
			<groupId>com.typesafe</groupId>
			<artifactId>config</artifactId>
			<version>1.3.3</version>
		</dependency>
	</dependencies>
</project>
==========================================================
package com.org.abc

import org.apache.spark._
import org.apache.spark.sql._
import org.apache.spark.sql.Row
import org.apache.spark.sql.SQLContext
import org.apache.spark.sql.SparkSession

import com.mongodb.spark._
import com.mongodb.spark.MongoSpark
import com.mongodb.spark.config._
import com.mongodb.spark.config.ReadConfig
import com.mongodb.spark.config.WriteConfig
import com.mongodb.spark.sql._
import com.typesafe.config.ConfigFactory
import org.apache.spark.sql.functions._
import jodd.typeconverter.Convert
import org.apache.hadoop.fs.FileSystem
import org.apache.hadoop.fs.Path
import com.util.abc._
import org.apache.spark.SparkConf
import org.apache.hadoop.io.compress.CompressionCodec
import org.apache.hadoop.fs.{ FileSystem, FileUtil, Path }
import org.apache.hadoop.conf.Configuration
import org.apache.spark.sql.hive.HiveContext
import java.sql.Date

/**
* @author Rehman Shaik
* @version 1.0
*
* Hive to Mongo Ingestion class loads data from Hive tables to Mongo collection for historical, incremental and even unprocessed old partitions.
*/

object HiveToMongo {
  def main(args: Array[String]): Unit = {

    val spark: SparkSession = getSparkContext()
    val sqlcontext = spark.sqlContext
    val sparkContext = spark.sparkContext

    val currentloadTime = DateUtil.getCurrentDate("yyyyMMdd")

    val mongoSqlContext = SQLContext.getOrCreate(sparkContext)
    import mongoSqlContext.implicits._

    val hostUrl = ConfigFactory.load().getString("host_url")
    println(" printing hostUrl " + hostUrl)

    val database = ConfigFactory.load().getString("database")
    println(" printing database value " + database)

    val auditTablename = ConfigFactory.load().getString("hive.member.db.audit.table")

    val job_configuration = ConfigFactory.load().getString("job_config")
    println(" printing job_configuration value " + job_configuration)

    val load_start_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")

    val readConfig = ReadConfig(Map("uri" -> hostUrl, "database" -> database, "collection" -> job_configuration))

    var customRdd = MongoSpark.load(sparkContext, readConfig)
    println(" printing customRdd value " + customRdd)

    val jobName = if (args.length > 0) args(0) else "member_details"
    println("Job Name::" + jobName)

    var filteredRdd = customRdd.filter(doc => doc.getString("job_name") == jobName)

    var sourceCollection = filteredRdd.first.getString("collection_name")

    var maxDtQuery = filteredRdd.first.getString("hive_maxquery")

    var Sourcetablename = maxDtQuery.split("""\ """).last

    var maxloadDt = sqlcontext.sql(maxDtQuery)

    var maxLoadIngestionDt: String = maxloadDt.first().getString(0)

    if (args.length > 1 && args(1).equals("hist")) {
      var secondArgmt: String = args(1)

      var queries = filteredRdd.first.getString("hive_query")

      var partitionDF = sqlcontext.sql(queries)

      partitionDF = partitionDF.orderBy(col("loadDtm").desc)

      var hiveCount = partitionDF.count()

      var collectionName = filteredRdd.first.getString("collection_name")
      var db = filteredRdd.first.getString("database")

      if (!collectionName.isEmpty()) {
        val writeConfig = WriteConfig(Map(
          "uri" -> hostUrl,
          "database" -> db, "collection" -> collectionName))
        MongoSpark.save(partitionDF, writeConfig)
        //MongoSpark.save(partitionDF.write.mode(SaveMode.Append), writeConfig)
      } else {
        println("Collection is empty")
      }

      val auditTable = ConfigFactory.load().getString("hive.member.db.audit.table")

      var maxloadID = sqlcontext.sql(" select max(btch_load_id) from " + auditTable)
      var load_id = maxloadID.first().getString(0)

      var maxLoadid1: Int = if (load_id == null || load_id == "") 1 else load_id.toInt

      maxLoadid1 = maxLoadid1 + 1

      var maxLoadid = maxLoadid1

      val jobname: String = "hive2mongo"
      var jobsts: String = "Total Source Records"
      val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")
      sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "','" + hiveCount + "','" + jobsts + "'")

    } else {

      val loadIngestionDt = if (args.length > 1) args(1) else maxLoadIngestionDt
      val queries = filteredRdd.first.getString("hive_query")
      val partitionDF = sqlcontext.sql(queries.concat(" and tbl1.load_ingstn_id=").concat("'").concat(loadIngestionDt).concat("'"))
      var hiveCount = partitionDF.distinct().count()

      val collectionName = filteredRdd.first.getString("collection_name")
      val db = filteredRdd.first.getString("database")
      if (!collectionName.isEmpty()) {
        val writeConfig = WriteConfig(Map(
          "uri" -> hostUrl,
          "database" -> db, "collection" -> collectionName))
        MongoSpark.save(partitionDF, writeConfig)
      } else {
        println("Collection is empty")
      }

      val auditTable = ConfigFactory.load().getString("hive.member.db.audit.table")
      var maxloadID = sqlcontext.sql(" select max(btch_load_id) from " + auditTable)
      var load_id = maxloadID.first().getString(0)
      //.getString(0)
      // println(" printing load_id value " + load_id)

      var maxLoadid1: Int = if (load_id == null || load_id == "") 1 else load_id.toInt
      // println("printing maxLoadid1 step1 value " + maxLoadid1)

      maxLoadid1 = maxLoadid1 + 1
      // println("printing maxLoadid1 step2 value " + maxLoadid1)
      var maxLoadid2 = maxLoadid1
      // println("printing maxLoadid value " + maxLoadid)

      val jobname: String = "hive2mongo"
      var jobsts: String = "Total Source Records"
      val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")
      sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "','" + hiveCount + "','" + jobsts + "'")

    }

  }

  def getSparkContext(): SparkSession = {
    val hostUrl = ConfigFactory.load().getString("host_url")

    val hiveMetastore = ConfigFactory.load().getString("hive_metastore_url")
    println(" printing hiveMetastore " + hiveMetastore)
    val spark = SparkSession.builder().enableHiveSupport()
      .master("yarn")

      .appName("MongoSparkConnector")
      .config("spark.mongodb.input.uri", hostUrl)
      .config("spark.mongodb.output.uri", hostUrl)
      .config("hive.metastore.uris", hiveMetastore)
      .getOrCreate()
    spark
  }

  object ReadHive {
    val sparkContext: SparkContext = new SparkContext()
  }

  def getHadoopConfiguration: Configuration = {
    ReadHive.sparkContext.hadoopConfiguration
  }

}  
      

==============================================
existing code june24

package com.org.abc

import org.apache.spark._
import org.apache.spark.sql._
import org.apache.spark.sql.Row
import org.apache.spark.sql.SQLContext
import org.apache.spark.sql.SparkSession

import com.mongodb.spark._
import com.mongodb.spark.MongoSpark
import com.mongodb.spark.config._
import com.mongodb.spark.config.ReadConfig
import com.mongodb.spark.config.WriteConfig
import com.mongodb.spark.sql._
import com.typesafe.config.ConfigFactory
import org.apache.spark.sql.functions._
import jodd.typeconverter.Convert
import org.apache.hadoop.fs.FileSystem
import org.apache.hadoop.fs.Path
import com.util.abc._
import org.apache.spark.SparkConf
//import org.apache.spark.sql.hive.HiveContext
import org.apache.hadoop.io.compress.CompressionCodec
import org.apache.hadoop.fs.{ FileSystem, FileUtil, Path }
import org.apache.hadoop.conf.Configuration
import org.apache.spark.sql.hive.HiveContext
import java.sql.Date
import org.apache.spark.sql.functions.countDistinct
//import scala.collection.generic.BitOperations.Long

/**
* @author Rehman Shaik
* @version 1.0
*
* Hive to Mongo Ingestion Process class
*/

object HiveToMongo {
  def main(args: Array[String]): Unit = {

    val spark: SparkSession = getSparkContext()
    val sqlcontext = spark.sqlContext
    val sparkContext = spark.sparkContext

    val currentloadTime = DateUtil.getCurrentDate("yyyyMMdd")

    val mongoSqlContext = SQLContext.getOrCreate(sparkContext)
    import mongoSqlContext.implicits._

    val hostUrl = ConfigFactory.load().getString("host_url")
    println(" printing hostUrl " + hostUrl)

    val database = ConfigFactory.load().getString("database")
    println(" printing database value " + database)

    val auditTablename = ConfigFactory.load().getString("hive.member.db.audit.table")

    val job_configuration = ConfigFactory.load().getString("job_config")
    println(" printing job_configuration value " + job_configuration)

    val load_start_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")

    val readConfig = ReadConfig(Map("uri" -> hostUrl, "database" -> database, "collection" -> job_configuration))

    // val readConfig = ReadConfig(Map("uri" -> "mongodb://srcdpdsrw:%40nthemDPdsrw@va33dlvmdb001.wellpoint.com:37043/PDS?authSource=PDS", "database" -> "PDS", "collection" -> "spark_job_config"))

    var customRdd = MongoSpark.load(sparkContext, readConfig)
    println(" printing customRdd value " + customRdd)

    val jobName = if (args.length > 0) args(0) else "member_details"
    println("Job Name::" + jobName)

    var filteredRdd = customRdd.filter(doc => doc.getString("job_name") == jobName)
    println("printing filteredRdd value " + filteredRdd)
    println(filteredRdd.count)

    println("hive_query::" + filteredRdd.first.getString("hive_query"))
    println("collection_name::" + filteredRdd.first.getString("collection_name"))

    var sourceCollection = filteredRdd.first.getString("collection_name")
    println("sourceCollection:" + sourceCollection)

    var maxDtQuery = filteredRdd.first.getString("hive_maxquery")
    println(" printing maxDtQuery value " + maxDtQuery)

    var Sourcetablename = maxDtQuery.split("""\ """).last
    //Sourcetablename = Sourcetablename.split(""".""").last
    println(" printing Sourcetablename value " + Sourcetablename)

    var maxloadDt = sqlcontext.sql(maxDtQuery)
    println(" printing maxloadDt value " + maxloadDt)

    var maxLoadIngestionDt: String = maxloadDt.first().getString(0)
    println(" printing max LoadIngestionDt value " + maxLoadIngestionDt)

    if (args.length > 1 && args(1).equals("hist")) {
      var secondArgmt: String = args(1)
      println(" printing secondArgmt value::" + secondArgmt)

      //var histquery = filteredRdd.first.getString("hive_histquery")
      //println(" printing queries value " + histquery)
      
      var histquery = filteredRdd.first.getString("hive_query")
      println(" printing queries value " + histquery)
      
      //var finalhistquery = histquery.concat(") tbl1 where tbl1.rnum = 1")
      var finalhistquery = histquery.concat(") tbl1 where tbl1.rnum = 1 and tbl1.loadingstnid is not null")

//      histquery = sqlcontext.sql(histquery.concat(") tbl1 where tbl1.rnum = 1"))
      
      var partitionDF = sqlcontext.sql(finalhistquery)
      
      
      //println(" printing partitionDF value " + partitionDF.show())
      
      //  var partitionDF = sqlcontext.sql(queries.concat(" LIMIT 30"))
   //   var partitionDF = sqlcontext.sql(histquery)
      //      partitionDF = partitionDF.orderBy(col("loadDtm").desc)
      println(" printing partitionDF value " + partitionDF.show(5))

      var hiveCount: Int = partitionDF.count().intValue()
      //      var hiveCount: Int = partitionDF.agg(countDistinct("_id")).
      println(" printing hiveCount value " + hiveCount)

      var collectionName = filteredRdd.first.getString("collection_name")
      var db = filteredRdd.first.getString("database")

      println("mongo collection::" + collectionName)
      println("mongo database::" + db)

      if (!collectionName.isEmpty()) {
        val writeConfig = WriteConfig(Map(
          "uri" -> hostUrl,
          "database" -> db, "collection" -> collectionName))
        MongoSpark.save(partitionDF, writeConfig)
      } else {
        println("Collection is empty")
      }

      var readaudit = ReadConfig(Map("uri" -> hostUrl, "database" -> db, "collection" -> collectionName))
      var mongoDF = mongoSqlContext.loadFromMongoDB(readaudit)
      println("printing the dataframe read " + mongoDF.show(10))

      //var mongoDF = dfAudit.filter($"loadingstnid".contains(loadIngestionDt))
      // println("printing the mongo dataframe " + mongoDF)

      var mongoCount: Int = mongoDF.count().intValue()
      println("printing the mongo count " + mongoCount)

      var hiveMongoDiff: Long = hiveCount - mongoCount
      println("printing hiveMongoDiff value " + hiveMongoDiff)

      if (hiveMongoDiff > 0) {

        // var inputDF = partitionDF.as("hive").join(mongoDF.as("mongofeed"), $"hive._id" === $"mongofeed._id", "inner").select("hive.*")
        //var rjctrecordsDF = partitionDF.except(inputDF).repartition(10)
        //var rjctrecordsDF = partitionDF.sort("_id").except(mongoDF.sort("_id")).repartition(1)

        var partitionDFKey = partitionDF.select($"_id")
        
        println(" printing partitionDFKey " + partitionDFKey.show(10))
        
        var mongoDFDFKey = mongoDF.select($"_id")
        
        println(" printing mongoDFDFKey " + mongoDFDFKey.show(10))

        var rjctrecordsDF = partitionDFKey.except(mongoDFDFKey)
        
         rjctrecordsDF = rjctrecordsDF.withColumn("load_ingstn_id", lit(maxLoadIngestionDt)).withColumn("load_dt", lit(currentloadTime))
        
//        println(" printing rejectedrecords " + rjctrecordsDF.show())
//        
//        var staleMongoDF = mongoDFDFKey.except(partitionDFKey)
        

        // var rjctrecordsDF = partitionDF.except(inputDF).repartition(1)
        println(" printing rejectedrecords " + rjctrecordsDF.show())
        // rjctrecordsDF = rjctrecordsDF.drop(rjctrecordsDF.col("_id"))
        rjctrecordsDF = rjctrecordsDF.repartition(1)
        
//        println(" printing stale mongo df " + staleMongoDF.show())
//        
//        staleMongoDF = staleMongoDF.limit(10)
         
//        println(" printing stale staleMongoDF " + staleMongoDF.show())
         
        val auditTable = ConfigFactory.load().getString("hive.member.db.audit.table")
        var rejectTable = Sourcetablename.concat("_rjct")

        sqlcontext.setConf("hive.exec.dynamic.partition", "true")
        sqlcontext.setConf("hive.exec.dynamic.partition.mode", "nonstrict")
        rjctrecordsDF.write.mode(SaveMode.Overwrite).insertInto(rejectTable)
        
//        
//        staleMongoDF.write.mode(SaveMode.Overwrite).insertInto(rejectTable)

        var maxloadID = sqlcontext.sql(" select max(btch_load_id) from " + auditTable)
        var load_id = maxloadID.first().getString(0)
        println(" printing load_id value " + load_id)

        //    val a = if (i == 1) x else y
        var maxLoadid1: Int = if (load_id == null || load_id == "") 1 else load_id.toInt
        println("printing maxLoadid1 step1 value " + maxLoadid1)
        maxLoadid1 = maxLoadid1 + 1
        println("printing maxLoadid1 step2 value " + maxLoadid1)
        var maxLoadid2 = maxLoadid1
        println("printing maxLoadid value " + maxLoadid2)

        val jobname: String = "hive2mongo"
        var jobsts: String = "Unprocessed Records"
        val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")
//        sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "','" + hiveCount + "','" + mongoCount + "','" + hiveMongoDiff + "','" + jobsts + "'")
        sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "', ' " + hiveCount + " ' , ' " + mongoCount + " ' , ' " + hiveMongoDiff + " ' ,'" + jobsts + "'")
        
      }
      else
      {
        val auditTable = ConfigFactory.load().getString("hive.member.db.audit.table")
        var maxloadID = sqlcontext.sql(" select max(btch_load_id) from " + auditTable)
        var load_id = maxloadID.first().getString(0)
        println(" printing load_id value " + load_id)

        //    val a = if (i == 1) x else y
        var maxLoadid1: Int = if (load_id == null || load_id == "") 1 else load_id.toInt
        println("printing maxLoadid1 step1 value " + maxLoadid1)
        maxLoadid1 = maxLoadid1 + 1
        println("printing maxLoadid1 step2 value " + maxLoadid1)
        var maxLoadid2 = maxLoadid1
        println("printing maxLoadid value " + maxLoadid2)
        
        val jobname: String = "hive2mongo"
        var jobsts: String = "Processed Records"
        val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")
        sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "', ' " + hiveCount + " ' , ' " + mongoCount + " ' , ' " + hiveMongoDiff + " ' ,'" + jobsts + "'")

      }
    } else {

      val loadIngestionDt = if (args.length > 1) args(1) else maxLoadIngestionDt
      println(" printing loadIngestionDt value::" + loadIngestionDt)

      var queries = filteredRdd.first.getString("hive_query")
      println(" printing queries value " + queries)

      //      var queries = filteredRdd.first.getString("hive_query")
      //      println(" printing queries value " + queries)

      //  var subQuery = filteredRdd.first.getString("hive_subquery")
      //  println(" printing queries value " + subQuery)

     // var finalQuery = queries.concat("'").concat(loadIngestionDt).concat("')").concat(subQuery).concat("'").concat(loadIngestionDt).concat("'")

    //  val partitionDF = sqlcontext.sql(queries.concat(" and load_ingstn_id=").concat("'").concat(loadIngestionDt).concat("'"))
      
      
      val partitionDF = sqlcontext.sql(queries.concat(" where load_ingstn_id=").concat("'").concat(loadIngestionDt).concat("') tbl1 where tbl1.rnum = 1 and tbl1.loadingstnid is not null"))
      println(" printing partitionDF value " + partitionDF.show())
      
      //println(" printing queries value " + finalQuery)

      // val partitionDF = sqlcontext.sql(queries.concat(" where load_ingstn_id=").concat("'").concat(loadIngestionDt).concat("' LIMIT 20"))
      //      val partitionDF = sqlcontext.sql(queries.concat(" and load_ingstn_id=").concat("'").concat(loadIngestionDt).concat("'"))
      //      var partitionDF = sqlcontext.sql(queries.concat(" and tbl1.load_ingstn_id=").concat("'").concat(loadIngestionDt).concat("'"))

      //var partitionDF = sqlcontext.sql(finalQuery)

      
      
     // println(" printing partitionDF value " + partitionDF.show())

      var hiveCount: Int = partitionDF.count().intValue()
      //var hiveCount: Int = partitionDF.agg(countDistinct("_id")).toString().toInt
      //var hiveCount: Long = partitionDF.agg(countDistinct("_id")).toString().toLong
      println(" printing hiveCount value " + hiveCount)

      val collectionName = filteredRdd.first.getString("collection_name")
      val db = filteredRdd.first.getString("database")
      if (!collectionName.isEmpty()) {
        val writeConfig = WriteConfig(Map(
          "uri" -> hostUrl,
          "database" -> db, "collection" -> collectionName))
        MongoSpark.save(partitionDF, writeConfig)
      } else {
        println("Collection is empty")
      }

      println("mongo collection::" + collectionName)
     println("mongo database::" + db)

      val readaudit = ReadConfig(Map("uri" -> hostUrl, "database" -> db, "collection" -> collectionName))

      var dfAudit = mongoSqlContext.loadFromMongoDB(readaudit)

      println("printing the dataframe read " + dfAudit.show(10))

      var mongoDF = dfAudit.filter($"loadingstnid".contains(loadIngestionDt))
      println("printing the mongo dataframe " + mongoDF)

      var mongoCount: Int = dfAudit.filter($"loadingstnid".contains(loadIngestionDt)).count().intValue()
      // var mongoCount: Long = dfAudit.filter($"loadingstnid".contains(loadIngestionDt)).count().longValue()
      println("printing the mongo count " + mongoCount)

      var hiveMongoDiff: Int = hiveCount - mongoCount
      println("printing hiveMongoDiff value " + hiveMongoDiff)

      if (hiveMongoDiff > 0) {

        // var inputDF = partitionDF.as("hive").join(mongoDF.as("mongofeed"), $"hive._id" === $"mongofeed._id", "inner").select("hive.*")

        var partitionDFKey = partitionDF.select($"_id")
        var inputDFKey = mongoDF.select($"_id")

        var rjctrecordsDF = partitionDFKey.except(inputDFKey)
        // var rjctrecordsDF = partitionDF.sort("_id").except(mongoDF.sort("_id")).repartition(1)
        //var rjctrecordsDF = partitionDF.except(inputDF).repartition(1)
        
        rjctrecordsDF = rjctrecordsDF.withColumn("load_ingstn_id", lit(maxLoadIngestionDt)).withColumn("load_dt", lit(currentloadTime))

        println(" printing rejectedrecords " + rjctrecordsDF.show())
        
//        var rjctrecordsDF1 = inputDFKey.except(partitionDFKey)
//        
//        rjctrecordsDF1 = rjctrecordsDF1.withColumn("load_ingstn_id", lit(maxLoadIngestionDt)).withColumn("load_dt", lit(currentloadTime))
//        
//        println(" printing rejectedrecords " + rjctrecordsDF1.show())

        //        rjctrecordsDF = rjctrecordsDF.drop(rjctrecordsDF.col("_id"))

        rjctrecordsDF = rjctrecordsDF.repartition(1)

        val auditTable = ConfigFactory.load().getString("hive.member.db.audit.table")
        var rejectTable = Sourcetablename.concat("_rjct")

        sqlcontext.setConf("spark.sql.parquet.compression.codec", "snappy")
        sqlcontext.setConf("hive.exec.dynamic.partition", "true")
        sqlcontext.setConf("hive.exec.dynamic.partition.mode", "nonstrict")
        rjctrecordsDF.write.mode(SaveMode.Overwrite).insertInto(rejectTable)
//        rjctrecordsDF1.write.mode(SaveMode.Overwrite).insertInto(rejectTable)

        var maxloadID = sqlcontext.sql("select max(btch_load_id) from " + auditTable)
        var load_id = maxloadID.first().getString(0)
        println(" printing load_id value " + load_id)

        //    val a = if (i == 1) x else y
        var maxLoadid1: Int = if (load_id == null || load_id == "") 1 else load_id.toInt
        println("printing maxLoadid1 step1 value " + maxLoadid1)

        maxLoadid1 = maxLoadid1 + 1
        println("printing maxLoadid1 step2 value " + maxLoadid1)
        var maxLoadid2 = maxLoadid1
        println("printing maxLoadid value " + maxLoadid2)

        val jobname: String = "hive2mongo"
        var jobsts: String = "Unprocessed Records"
        val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")

     //   sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "','" + hiveCount + "','" + mongoCount + "','" + hiveMongoDiff + "','" + jobsts + "'")
              sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "', ' " + hiveCount + " ' , ' " + mongoCount + " ' , ' " + hiveMongoDiff + " ' ,'" + jobsts + "'")
      } else {

        val auditTable = ConfigFactory.load().getString("hive.member.db.audit.table")
        var loadIDDF = sqlcontext.sql("select max(btch_load_id) from " + auditTable)
        var load_id = loadIDDF.first().getString(0)
        println(" printing load_id value " + load_id)

        //    val a = if (i == 1) x else y
        var maxLoadid1: Int = if (load_id == null || load_id == "") 1 else load_id.toInt
        println("printing maxLoadid1 step1 value " + maxLoadid1)
        maxLoadid1 = maxLoadid1 + 1
        println("printing maxLoadid1 step2 value " + maxLoadid1)

        var maxLoadid2 = maxLoadid1
        println("printing maxLoadid2 value " + maxLoadid2)

        val jobname: String = "hive2mongo"
        var jobsts: String = "Processed Records"
        val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")

//        sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "','" + hiveCount + "','" + mongoCount + "','" + hiveMongoDiff + "','" + jobsts + "'")
             sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "', ' " + hiveCount + " ' , ' " + mongoCount + " ' , ' " + hiveMongoDiff + " ' ,'" + jobsts + "'")
      }

    }

  }
  def getSparkContext(): SparkSession = {
    val hostUrl = ConfigFactory.load().getString("host_url")
    println(" printing hostUrl " + hostUrl)

    val hiveMetastore = ConfigFactory.load().getString("hive_metastore_url")
    println(" printing hiveMetastore " + hiveMetastore)
    val spark = SparkSession.builder().enableHiveSupport()
      .master("yarn")
      //  .master("local")
      .appName("MongoSparkConnector")
      .config("spark.mongodb.input.uri", hostUrl)
      .config("spark.mongodb.output.uri", hostUrl)
      .config("hive.metastore.uris", hiveMetastore)
      .getOrCreate()
    spark
  }

  object ReadHive {
    val sparkContext: SparkContext = new SparkContext()
  }

  def getHadoopConfiguration: Configuration = {
    ReadHive.sparkContext.hadoopConfiguration
  }

}  
      
==========================================================
existing code june20

package com.org.abc

import org.apache.spark._
import org.apache.spark.sql._
import org.apache.spark.sql.Row
import org.apache.spark.sql.SQLContext
import org.apache.spark.sql.SparkSession

import com.mongodb.spark._
import com.mongodb.spark.MongoSpark
import com.mongodb.spark.config._
import com.mongodb.spark.config.ReadConfig
import com.mongodb.spark.config.WriteConfig
import com.mongodb.spark.sql._
import com.typesafe.config.ConfigFactory
import org.apache.spark.sql.functions._
import jodd.typeconverter.Convert
import org.apache.hadoop.fs.FileSystem
import org.apache.hadoop.fs.Path
import com.util.abc._
import org.apache.spark.SparkConf
import org.apache.hadoop.io.compress.CompressionCodec
import org.apache.hadoop.fs.{ FileSystem, FileUtil, Path }
import org.apache.hadoop.conf.Configuration
import org.apache.spark.sql.hive.HiveContext
import java.sql.Date

/**
* @author Rehman Shaik
* @version 1.0
*
* Hive to Mongo Ingestion class loads data from Hive tables to Mongo collection for historical, incremental and even unprocessed old partitions.
*/

object HiveToMongo {
  def main(args: Array[String]): Unit = {

    val spark: SparkSession = getSparkContext()
    val sqlcontext = spark.sqlContext
    val sparkContext = spark.sparkContext

    val currentloadTime = DateUtil.getCurrentDate("yyyyMMdd")

    val mongoSqlContext = SQLContext.getOrCreate(sparkContext)
    import mongoSqlContext.implicits._

    val hostUrl = ConfigFactory.load().getString("host_url")
    println(" printing hostUrl " + hostUrl)

    val database = ConfigFactory.load().getString("database")
    println(" printing database value " + database)

    val auditTablename = ConfigFactory.load().getString("hive.member.db.audit.table")

    val job_configuration = ConfigFactory.load().getString("job_config")
    println(" printing job_configuration value " + job_configuration)

    val load_start_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")

    val readConfig = ReadConfig(Map("uri" -> hostUrl, "database" -> database, "collection" -> job_configuration))

    var customRdd = MongoSpark.load(sparkContext, readConfig)
    println(" printing customRdd value " + customRdd)

    val jobName = if (args.length > 0) args(0) else "member_details"
    println("Job Name::" + jobName)

    var filteredRdd = customRdd.filter(doc => doc.getString("job_name") == jobName)

    var sourceCollection = filteredRdd.first.getString("collection_name")

    var maxDtQuery = filteredRdd.first.getString("hive_maxquery")

    var Sourcetablename = maxDtQuery.split("""\ """).last

    var maxloadDt = sqlcontext.sql(maxDtQuery)

    var maxLoadIngestionDt: String = maxloadDt.first().getString(0)

    if (args.length > 1 && args(1).equals("hist")) {
      var secondArgmt: String = args(1)

      var queries = filteredRdd.first.getString("hive_query")

      var partitionDF = sqlcontext.sql(queries)

      partitionDF = partitionDF.orderBy(col("loadDtm").desc)

      var hiveCount = partitionDF.count()

      var collectionName = filteredRdd.first.getString("collection_name")
      var db = filteredRdd.first.getString("database")

      if (!collectionName.isEmpty()) {
        val writeConfig = WriteConfig(Map(
          "uri" -> hostUrl,
          "database" -> db, "collection" -> collectionName))
        MongoSpark.save(partitionDF, writeConfig)
        //MongoSpark.save(partitionDF.write.mode(SaveMode.Append), writeConfig)
      } else {
        println("Collection is empty")
      }

      val auditTable = ConfigFactory.load().getString("hive.member.db.audit.table")

      var maxloadID = sqlcontext.sql(" select max(btch_load_id) from " + auditTable)
      var load_id = maxloadID.first().getString(0)

      var maxLoadid1: Int = if (load_id == null || load_id == "") 1 else load_id.toInt

      maxLoadid1 = maxLoadid1 + 1

      var maxLoadid = maxLoadid1

      val jobname: String = "hive2mongo"
      var jobsts: String = "Total Source Records"
      val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")
      sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "','" + hiveCount + "','" + jobsts + "'")

    } else {

      val loadIngestionDt = if (args.length > 1) args(1) else maxLoadIngestionDt
      val queries = filteredRdd.first.getString("hive_query")
      val partitionDF = sqlcontext.sql(queries.concat(" and tbl1.load_ingstn_id=").concat("'").concat(loadIngestionDt).concat("'"))
      var hiveCount = partitionDF.distinct().count()

      val collectionName = filteredRdd.first.getString("collection_name")
      val db = filteredRdd.first.getString("database")
      if (!collectionName.isEmpty()) {
        val writeConfig = WriteConfig(Map(
          "uri" -> hostUrl,
          "database" -> db, "collection" -> collectionName))
        MongoSpark.save(partitionDF, writeConfig)
      } else {
        println("Collection is empty")
      }

      val auditTable = ConfigFactory.load().getString("hive.member.db.audit.table")
      var maxloadID = sqlcontext.sql(" select max(btch_load_id) from " + auditTable)
      var load_id = maxloadID.first().getString(0)
      //.getString(0)
      // println(" printing load_id value " + load_id)

      var maxLoadid1: Int = if (load_id == null || load_id == "") 1 else load_id.toInt
      // println("printing maxLoadid1 step1 value " + maxLoadid1)

      maxLoadid1 = maxLoadid1 + 1
      // println("printing maxLoadid1 step2 value " + maxLoadid1)
      var maxLoadid2 = maxLoadid1
      // println("printing maxLoadid value " + maxLoadid)

      val jobname: String = "hive2mongo"
      var jobsts: String = "Total Source Records"
      val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")
      sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "','" + hiveCount + "','" + jobsts + "'")

    }

  }

  def getSparkContext(): SparkSession = {
    val hostUrl = ConfigFactory.load().getString("host_url")

    val hiveMetastore = ConfigFactory.load().getString("hive_metastore_url")
    println(" printing hiveMetastore " + hiveMetastore)
    val spark = SparkSession.builder().enableHiveSupport()
      .master("yarn")

      .appName("MongoSparkConnector")
      .config("spark.mongodb.input.uri", hostUrl)
      .config("spark.mongodb.output.uri", hostUrl)
      .config("hive.metastore.uris", hiveMetastore)
      .getOrCreate()
    spark
  }

  object ReadHive {
    val sparkContext: SparkContext = new SparkContext()
  }

  def getHadoopConfiguration: Configuration = {
    ReadHive.sparkContext.hadoopConfiguration
  }

}  
      



