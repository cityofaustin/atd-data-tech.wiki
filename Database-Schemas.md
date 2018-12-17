waze_archive:

```sql
--
-- Name: waze_archive; Type: TABLE; Schema: api; Owner: atduser
--

CREATE TABLE api.waze_archive (
    country text NOT NULL,
    nthumbsup integer NOT NULL,
    city text,
    reportrating integer NOT NULL,
    confidence integer NOT NULL,
    reliability integer NOT NULL,
    type text NOT NULL,
    uuid text NOT NULL,
    magvar integer NOT NULL,
    subtype text NOT NULL,
    street text,
    reportdescription text,
    pubmillis text NOT NULL,
    longitude double precision NOT NULL,
    latitude double precision NOT NULL,
    roadtype integer
);


ALTER TABLE api.waze_archive OWNER TO atduser;
GRANT SELECT,INSERT,DELETE,UPDATE ON TABLE api.waze_archive TO super_user;
GRANT SELECT ON TABLE api.waze_archive TO web_anon;
```

signal_pms

```sql
--
-- Name: signal_pms; Type: TABLE; Schema: api; Owner: atduser
--

CREATE TABLE api.signal_pms (
    signal_id text NOT NULL,
    fulcrum_id text NOT NULL,
    pm_completed_date date NOT NULL,
    modified_date timestamp without time zone NOT NULL,
    pm_completed_by text
);


ALTER TABLE api.signal_pms OWNER TO atduser;
GRANT ALL ON TABLE api.signal_pms TO super_user;
GRANT SELECT ON TABLE api.signal_pms TO web_anon;
```

