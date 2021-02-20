```mermaid
graph BT
  subgraph initramfs
    / === ibin[bin]
    / --- DEV((dev))
    / === ilib[lib]
    / --- proc((proc))
    / === tmp

    /   === usr
    usr === bin
    bin === ENV(env)

    tmp --- root
    tmp --- users((users))

    root --- RDEV((dev))
    root --- rproc((proc))
    root --- rtmp((tmp))

    root --- home((home))
  end

  subgraph usersfs
    .workdirs
    nodeos
    uroot[root]

    nodeos --- NDEV((dev))
    nodeos --- nproc((proc))
    nodeos --- ntmp((tmp))
  end

  home === .workdirs
  home === nodeos
  home === uroot

  users -.-> home

  DEV  -.- NDEV
  proc -.- nproc

  DEV  -.- RDEV
  proc -.- rproc

  subgraph todo
    fix_dlc_light_account
    learn_mermaid
  end

  subgraph ideas
    decide_on_retraining_proxy-->develop_retraining
    develop_retraining-->prove_live_retraining_works

    mix_in_qc_algorithm_tuning
    buisness_plan_for_predictor_app
  end

  subgraph skeletor                   
    email_skelator_about_ymca-->email_skelator_about_summer
    research_summer_childcare-->email_skelator_about_summer                
  end     

  subgraph financials               
    retirement_autopilot{retirement autopilot}
    intrum_alloc{interum_alloc}

    subgraph taxes
      should_i_rollover_max_to_roth_each_year-->backdoor_roth_conversion
      prepare_tax_docs
      autotransfer_est_payments_to_money_market_and_back

   end %% taxes
  
            

  end

```

