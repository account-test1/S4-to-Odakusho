# S4-to-Odakusho
S4 to Odakusho
***************************Main Program Logic*********************
*&---------------------------------------------------------------------*
*& Report ZFI_ACTPAY_STATUS
*&---------------------------------------------------------------------*
*& Functional  ID: ZFSE-00102247                                       *
*& Development ID: ZDDE-00102248                                       *
*& Description: This program is used to Send Invoice status from S4 to *
*&              Odakusho basis Contract id through proxy               *
*&---------------------------------------------------------------------*
*& Change Log:                                                         *
*& Who             Date             CR             TEXT                *
*& CHINTRE3        29-Sep-2025      1100276130     Initial Development *
*&---------------------------------------------------------------------*
REPORT zfi_actpay_status.
* Top Include
INCLUDE zfi_actpay_status_top.
* Selection Screen Include
INCLUDE zfi_actpay_status_sel.

INITIALIZATION.
  DATA(go_paysts) = NEW zfi_cl_actpay_status( ).

* Default Selection Screen
  go_paysts->default_sel_screen( IMPORTING er_blart = s_blart[]
                                           er_xblnr = s_xblnr[]
                                           er_augbl = s_augbl[] ).

AT SELECTION-SCREEN ON s_bukrs.
* Validate Company Code & Authority Check
  go_paysts->validate_bukrs( EXPORTING ir_bukrs = s_bukrs[]
                             IMPORTING er_bukrs = gr_bukrs ).

AT SELECTION-SCREEN ON s_blart.
* Validate Document Type
  go_paysts->validate_blart( EXPORTING ir_blart = s_blart[] ).

START-OF-SELECTION.

  IF sy-batch EQ abap_true.
* Fetch Data
    go_paysts->fetch_data( EXPORTING ir_bukrs  = gr_bukrs
                                     ir_belnr  = s_belnr[]
                                     ir_gjahr  = s_gjahr[]
                                     ir_blart  = s_blart[]
                                     ir_xblnr  = s_xblnr[]
                                     ir_koart  = s_koart[]
                                     ir_augbl  = s_augbl[]
                                     ir_qsskz  = s_qsskz[]
                           IMPORTING et_final  = DATA(gt_final)
                                     et_excrec = DATA(gt_excrec) ).

* Prepare Final Data
    go_paysts->final_data( EXPORTING it_final      = gt_final
                                     it_excrec     = gt_excrec
                           IMPORTING et_final_data = gt_proxy_data ).
* Send Data to Proxy
    IF gt_proxy_data IS NOT INITIAL.
      go_paysts->send_proxy( EXPORTING it_proxy_data = gt_proxy_data ).
      go_paysts->display_alv( EXPORTING it_final = gt_proxy_data ).
    ELSE.
      MESSAGE e001(zfse_00102247).
    ENDIF.

  ELSE.
* Program execution not allowed in foreground
    MESSAGE i005(zfse_00102247).
  ENDIF.
  ****************************************************************************************
  ********************************TOP INCLUDE*********************************************
  DATA : gv_bukrs TYPE bukrs,
       gv_belnr TYPE belnr_d,
       gv_gjahr TYPE gjahr,
       gv_blart TYPE blart,
       gv_xblnr TYPE xblnr1,
       gv_koart TYPE koart,
       gv_augbl TYPE augbl,
       gv_qsskz TYPE qsskz,
       gr_bukrs TYPE RANGE OF bukrs.

DATA: gt_proxy_data TYPE zfi_dt_actual_payment_reco_tab.
***********************************************************************************************
<img width="982" height="448" alt="image" src="https://github.com/user-attachments/assets/69df8f2f-e8c4-4f77-97c2-ff55e9ca0b95" />
***********************************************************************************************
  METHOD default_sel_screen.
*&---------------------------------------------------------------------*
*& Functional  ID: ZFSE-00102247                                       *
*& Development ID: ZDDE-00102248                                       *
*& Description: This method is used to set default selection screen    *
*&---------------------------------------------------------------------*
*& Change Log:                                                         *
*& Who             Date             CR             TEXT                *
*& CHINTRE3        29-Sep-2025      1100276130     Initial Development *
*&---------------------------------------------------------------------*

    CONSTANTS: BEGIN OF lc_constants,
                 repid    TYPE progname   VALUE 'ZFI_ACTPAY_STATUS',
                 blart    TYPE zconst VALUE 'BLART',
                 augbl    TYPE zconst VALUE 'AUGBL',
                 xblnr    TYPE zconst VALUE 'XBLNR',
                 zclearac TYPE zconst VALUE 'ZCLEARAC',
               END OF lc_constants.

    CLEAR: er_blart, er_xblnr, er_augbl.

    SELECT const,
           counter,
           value
    FROM zconstants
    WHERE repid = @lc_constants-repid
    INTO TABLE @gt_constants.
    IF sy-subrc = 0.
      LOOP AT gt_constants ASSIGNING FIELD-SYMBOL(<fs_constants>).
        CASE <fs_constants>-const.
          WHEN lc_constants-blart.
            APPEND VALUE #( sign = gc_i
                          option = gc_ne
                          low = <fs_constants>-value ) TO er_blart.
          WHEN lc_constants-xblnr.
            APPEND VALUE #( sign = gc_i
                          option = gc_cp
                          low = <fs_constants>-value ) TO er_xblnr.
          WHEN lc_constants-augbl.
            APPEND VALUE #( sign = gc_e
                          option = gc_bt
                          low = <fs_constants>-value+0(10)
                          high = <fs_constants>-value+11(10) ) TO er_augbl.
            APPEND VALUE #( sign = gc_e
                         option = gc_bt
                         low = <fs_constants>-value+22(10)
                         high = <fs_constants>-value+33(10) ) TO er_augbl.
            APPEND VALUE #( sign = gc_e
                         option = gc_bt
                         low = <fs_constants>-value+44(10)
                         high = <fs_constants>-value+55(10) ) TO er_augbl.
        ENDCASE.
      ENDLOOP.
    ENDIF.

  ENDMETHOD.
  ******************************************************************************
    METHOD validate_bukrs.
*&---------------------------------------------------------------------*
*& Functional  ID: ZFSE-00102247                                       *
*& Development ID: ZDDE-00102248                                       *
*& Description: This method is used to validate company code           *
*&---------------------------------------------------------------------*
*& Change Log:                                                         *
*& Who             Date             CR             TEXT                *
*& CHINTRE3        29-Sep-2025      1100276130     Initial Development *
*&---------------------------------------------------------------------*
    DATA:ls_bukrs LIKE LINE OF gr_bukrs.

    CONSTANTS: lc_bukrs TYPE char5 VALUE 'BUKRS',
               lc_actvt TYPE char5 VALUE 'ACTVT',
               lc_i     TYPE char1 VALUE 'I',
               lc_eq    TYPE char2 VALUE 'EQ'.

    SELECT
    companycode
    INTO TABLE @DATA(lt_bukrs)
    FROM i_companycode
    WHERE companycode IN @ir_bukrs.
    IF sy-subrc = 0.

      LOOP AT lt_bukrs ASSIGNING FIELD-SYMBOL(<lfs_bukrs>).
        AUTHORITY-CHECK OBJECT 'F_BKPF_BUK'
        ID lc_bukrs FIELD <lfs_bukrs>
        ID lc_actvt FIELD '03'.
        IF sy-subrc = 0.
* the report should only consider if the user is authorized
* for all provided company codes.
          ls_bukrs-sign = lc_i.
          ls_bukrs-option = lc_eq.
          ls_bukrs-low = <lfs_bukrs>.
          APPEND ls_bukrs TO er_bukrs.
          CLEAR ls_bukrs.
        ENDIF.
      ENDLOOP.

    ENDIF.
* If no authorization for any company code entered in sel-screen
* missing authorization error gets populated
    IF er_bukrs IS INITIAL.
      MESSAGE e006(zfse_00102247).
    ENDIF.

  ENDMETHOD.
  ************************************************************************************
    METHOD validate_blart.
*&---------------------------------------------------------------------*
*& Functional  ID: ZFSE-00102247                                       *
*& Development ID: ZDDE-00102248                                       *
*& Description: This method is used to validate Document Type          *
*&---------------------------------------------------------------------*
*& Change Log:                                                         *
*& Who             Date             CR             TEXT                *
*& CHINTRE3        29-Sep-2025      1100276130     Initial Development *
*&---------------------------------------------------------------------*

* Validating Document type
    SELECT accountingdocumenttype
           INTO TABLE @DATA(lt_blart)
           FROM i_accountingdocumenttype
           WHERE accountingdocumenttype IN @ir_blart.
    IF lt_blart IS INITIAL.
      MESSAGE e002(zfse_00102247).
    ENDIF.

  ENDMETHOD.
  *******************************************************************************************
    METHOD fetch_data.
*&---------------------------------------------------------------------*
*& Functional  ID: ZFSE-00102247                                       *
*& Development ID: ZDDE-00102248                                       *
*& Description: This method is used to fetch the fields from views     *
*&---------------------------------------------------------------------*
*& Change Log:                                                         *
*& Who             Date             CR             TEXT                *
*& CHINTRE3        29-Sep-2025      1100276130     Initial Development *
*&---------------------------------------------------------------------*

    CONSTANTS: lc_gl    TYPE racct VALUE 'GL',
               lc_repid TYPE repid VALUE 'ZFI_ACTPAY_STATUS'.

    CLEAR: et_final,et_excrec.

    SELECT
    FROM i_journalentry AS a
    INNER JOIN i_journalentryitem AS b
     ON a~companycode                = b~companycode
     AND a~accountingdocument        = b~accountingdocument
     AND a~fiscalyear                = b~fiscalyear
    INNER JOIN zfi_i_bseg_view AS tax
     ON b~companycode                = tax~bukrs
     AND b~accountingdocument        = tax~belnr
     AND b~fiscalyear                = tax~gjahr
     AND b~debitcreditcode           = tax~shkzg
    LEFT JOIN i_supplier AS c
     ON c~supplier                   = b~supplier
    LEFT JOIN zconstants AS zcon
     ON zcon~repid                   = @lc_repid
     AND zcon~const                  = @lc_gl
    FIELDS DISTINCT
           a~companycode,
           a~fiscalyear,
           a~accountingdocument,
           a~accountingdocumenttype,
           a~postingdate,
           a~transactioncode,
           a~documentreferenceid,
           b~clearingdate,
           b~clearingaccountingdocument,
           b~amountincompanycodecurrency,
           b~documentitemtext,
           b~debitcreditcode,
           b~supplier,
           b~invoicereference,
           b~ledger,
           tax~qsskz,
           c~organizationbpname1
    WHERE a~companycode              IN @ir_bukrs
    AND a~accountingdocument         IN @ir_belnr
    AND a~fiscalyear                 IN @ir_gjahr
    AND a~accountingdocumenttype     IN @ir_blart
    AND a~documentreferenceid        IN @ir_xblnr
    AND b~financialaccounttype       IN @ir_koart
    AND b~clearingaccountingdocument IN @ir_augbl
    AND tax~qsskz                    IN @ir_qsskz
    AND zcon~value                   = b~ledger
    ORDER BY a~accountingdocument, a~documentreferenceid
    INTO TABLE @et_final.

    IF et_final IS NOT INITIAL.
      SELECT
      FROM i_journalentry AS a
      INNER JOIN i_journalentryitem AS b
       ON a~companycode            = b~companycode
       AND a~accountingdocument    = b~accountingdocument
       AND a~fiscalyear            = b~fiscalyear
      LEFT JOIN zconstants AS zcon
       ON zcon~repid               = @lc_repid
       AND zcon~const              = @lc_gl
      FIELDS DISTINCT
             b~companycode,
             b~accountingdocument,
             b~fiscalyear,
             b~clearingdate,
             b~ledger
      WHERE b~invoicereference     NE ' '
      AND a~companycode            IN @ir_bukrs
      AND a~accountingdocument     IN @ir_belnr
      AND a~fiscalyear             IN @ir_gjahr
      AND a~accountingdocumenttype IN @ir_blart
      AND a~documentreferenceid    IN @ir_xblnr
      AND zcon~value               = b~ledger
      INTO TABLE @et_excrec.
    ENDIF.


  ENDMETHOD.
  ****************************************************************************************
    METHOD final_data.
*&---------------------------------------------------------------------*
*& Functional  ID: ZFSE-00102247                                       *
*& Development ID: ZDDE-00102248                                       *
*& Description: This method is used to fill the data to send to output *
*&---------------------------------------------------------------------*
*& Change Log:                                                         *
*& Who             Date             CR             TEXT                *
*& CHINTRE3        29-Sep-2025      1100276130     Initial Development *
*&---------------------------------------------------------------------*

    DATA : lv_output_curr  TYPE c LENGTH 25,
           lv_currencycode TYPE c LENGTH 3 VALUE 'JPY',
           lv_003          TYPE char4,
           lv_071          TYPE char4.

    CONSTANTS: lc_071      TYPE char4 VALUE '071*',
               lc_003      TYPE char4 VALUE '003*',
               lc_100      TYPE i VALUE 100,
               lc_1        TYPE char1 VALUE '1',
               lc_zclearac TYPE zconst VALUE 'ZCLEARAC',
               lc_h        TYPE shkzg VALUE 'H'.

    DATA(lv_sys_date) = cl_fdt_obj_system_variables=>get_current_date( ).
    CLEAR: et_final_data.

    IF line_exists( gt_constants[ const = lc_zclearac value = lc_071 ] ).
      lv_071 = lc_071.
    ENDIF.
    IF line_exists( gt_constants[ const = lc_zclearac value = lc_003 ] ).
      lv_003 = lc_003.
    ENDIF.

    IF it_final IS NOT INITIAL.
      LOOP AT it_final ASSIGNING FIELD-SYMBOL(<lfs_final>) ELSE UNASSIGN.
*Currency conversion for Settlement Amount
        WRITE <lfs_final>-amountincompanycodecurrency CURRENCY lv_currencycode TO lv_output_curr NO-GROUPING.
        IF <lfs_final>-debitcreditcode = lc_h.
          lv_output_curr = <lfs_final>-amountincompanycodecurrency * lc_100 * -1.
        ELSE.
          lv_output_curr = <lfs_final>-amountincompanycodecurrency * lc_100.
        ENDIF.
        SHIFT lv_output_curr LEFT DELETING LEADING space.

        ASSIGN it_excrec[ companycode = <lfs_final>-companycode
                          accountingdocument = <lfs_final>-accountingdocument
                          fiscalyear = <lfs_final>-fiscalyear
                          clearingdate = <lfs_final>-clearingdate ] TO FIELD-SYMBOL(<lfs_excrec>) ELSE UNASSIGN.
        IF <lfs_excrec> IS ASSIGNED AND <lfs_final>-invoicereference NE space.
          CONTINUE.
        ENDIF.

        APPEND VALUE gty_proxy_data(
            agreement_document_number = <lfs_final>-documentreferenceid
            exp_year                  = <lfs_final>-fiscalyear
            voucher_no                = |{ <lfs_final>-fiscalyear }{ <lfs_final>-accountingdocument }|
            invo_line_item_no         = lc_1
            pre_approval_no           = space
            claimant_emp_no           = space
            payee_cd                  = <lfs_final>-supplier
            payee_name                = <lfs_final>-organizationbpname1
            bank_account_name         = space
            bank_account_no           = space
            scheduled_payment_date    = |{ <lfs_final>-clearingdate+0(4) }{ <lfs_final>-clearingdate+4(2) }{ <lfs_final>-clearingdate+6(2) }|
            approved_date             = |{ <lfs_final>-postingdate+0(4) }{ <lfs_final>-postingdate+4(2) }{ <lfs_final>-postingdate+6(2) }|
            settlement_amount         = lv_output_curr
            transfer_cost_center_cd   = space
            expense_type              = space
            expense_category_cd       = space
            expense_details_code      = space
            product_cd                = space
            status                    = COND #( WHEN <lfs_final>-clearingaccountingdocument = space
                                                THEN TEXT-000
                                                WHEN <lfs_final>-clearingaccountingdocument+0(4) CP lv_071
                                                THEN TEXT-001
                                                WHEN <lfs_final>-clearingaccountingdocument+0(4) CP lv_003 OR
                                                     <lfs_final>-accountingdocumenttype EQ TEXT-002 OR
                                                     <lfs_final>-transactioncode EQ TEXT-003
                                                THEN TEXT-004 )
            last_updated_date         = lv_sys_date
        ) TO gt_proxy_data.

        CLEAR: lv_output_curr,lv_sys_date,lv_currencycode.
      ENDLOOP.
    ENDIF.

    et_final_data = CORRESPONDING #( gt_proxy_data ).

  ENDMETHOD.
  *************************************************************************************************************
    METHOD send_proxy.
*&---------------------------------------------------------------------*
*& Functional  ID: ZFSE-00102247                                       *
*& Development ID: ZDDE-00102248                                       *
*& Description: This method is used to send to proxy structures        *
*&---------------------------------------------------------------------*
*& Change Log:                                                         *
*& Who             Date             CR             TEXT                *
*& CHINTRE3        29-Sep-2025      1100276130     Initial Development *
*&---------------------------------------------------------------------*
    DATA: lo_proxy     TYPE REF TO zfi_co_actual_amount_oa,
          lo_except    TYPE REF TO cx_ai_system_fault,
          ls_proxy     TYPE zfi_dt_actual_payment,
          ls_proxy_out TYPE zfi_mt_actual_payment,
          lv_err       TYPE string.

    ls_proxy-records = it_proxy_data.
    ls_proxy_out-mt_actual_payment = ls_proxy.


    TRY.
****  Call the method of the proxy class to send data
        CREATE OBJECT lo_proxy.
        CALL METHOD lo_proxy->actual_amount_oa
          EXPORTING
            output = ls_proxy_out.
      CATCH cx_ai_system_fault .
****-- In case of any exception then get the error message
        CREATE OBJECT lo_except.
        lv_err =  lo_except->errortext.
    ENDTRY.

    IF NOT lv_err IS INITIAL.
      MESSAGE e003(zfse_00102247).
    ELSE.
**** Commit work to put into PI queue
      CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'.
      MESSAGE s004(zfse_00102247).
    ENDIF.

  ENDMETHOD.
  ***********************************************************************************
    METHOD display_alv.
*&---------------------------------------------------------------------*
*& Functional  ID: ZFSE-00102247                                       *
*& Development ID: ZDDE-00102248                                       *
*& Description: This method is used to for ALV display                 *
*&---------------------------------------------------------------------*
*& Change Log:                                                         *
*& Who             Date             CR             TEXT                *
*& CHINTRE3        29-Sep-2025      1100276130     Initial Development *
*&---------------------------------------------------------------------*
    TYPES: BEGIN OF lty_final,
             agreement_document_number TYPE string,
             exp_year                  TYPE string,
             voucher_no                TYPE string,
             invo_line_item_no         TYPE string,
             pre_approval_no           TYPE string,
             claimant_emp_no           TYPE string,
             payee_cd                  TYPE string,
             payee_name                TYPE string,
             bank_account_name         TYPE string,
             bank_account_no           TYPE string,
             scheduled_payment_date    TYPE string,
             approved_date             TYPE string,
             settlement_amount         TYPE string,
             transfer_cost_center_cd   TYPE string,
             expense_type              TYPE string,
             expense_category_cd       TYPE string,
             expense_details_code      TYPE string,
             product_cd                TYPE string,
             status                    TYPE string,
             last_updated_date         TYPE string,
           END OF lty_final .

    TYPES : BEGIN OF lty_column_mapping,
              column_name TYPE c LENGTH 30,
              custom_name TYPE string,
            END OF lty_column_mapping.

    DATA: lt_final          TYPE TABLE OF lty_final,
          lt_column_mapping TYPE TABLE OF lty_column_mapping,
          lo_func           TYPE REF TO cl_salv_functions,
          lo_columns        TYPE REF TO cl_salv_columns_table,
          lo_column         TYPE REF TO cl_salv_column_table.

    CONSTANTS: lc_agreement_document_number TYPE char30 VALUE 'AGREEMENT_DOCUMENT_NUMBER',
               lc_exp_year                  TYPE char30 VALUE 'EXP_YEAR',
               lc_voucher_no                TYPE char30 VALUE 'VOUCHER_NO',
               lc_invo_line_item_no         TYPE char30 VALUE 'INVO_LINE_ITEM_NO',
               lc_pre_approval_no           TYPE char30 VALUE 'PRE_APPROVAL_NO',
               lc_claimant_emp_no           TYPE char30 VALUE 'CLAIMANT_EMP_NO',
               lc_payee_cd                  TYPE char30 VALUE 'PAYEE_CD',
               lc_payee_name                TYPE char30 VALUE 'PAYEE_NAME',
               lc_bank_account_name         TYPE char30 VALUE 'BANK_ACCOUNT_NAME',
               lc_bank_account_no           TYPE char30 VALUE 'BANK_ACCOUNT_NO',
               lc_scheduled_payment_date    TYPE char30 VALUE 'SCHEDULED_PAYMENT_DATE',
               lc_approved_date             TYPE char30 VALUE 'APPROVED_DATE',
               lc_settlement_amount         TYPE char30 VALUE 'SETTLEMENT_AMOUNT',
               lc_transfer_cost_center_cd   TYPE char30 VALUE 'TRANSFER_COST_CENTER_CD',
               lc_expense_type              TYPE char20 VALUE 'EXPENSE_TYPE',
               lc_expense_category_cd       TYPE char20 VALUE 'EXPENSE_CATEGORY_CD',
               lc_expense_details_code      TYPE char30 VALUE 'EXPENSE_DETAILS_CODE',
               lc_product_cd                TYPE char30 VALUE 'PRODUCT_CD',
               lc_status                    TYPE char30 VALUE 'STATUS',
               lc_last_updated_date         TYPE char30 VALUE 'LAST_UPDATED_DATE'.

    APPEND VALUE #( column_name = lc_agreement_document_number         custom_name = TEXT-006 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_exp_year                          custom_name = TEXT-007 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_voucher_no                        custom_name = TEXT-008 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_invo_line_item_no                 custom_name = TEXT-009 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_pre_approval_no                   custom_name = TEXT-010 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_claimant_emp_no                   custom_name = TEXT-011 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_payee_cd                          custom_name = TEXT-012 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_payee_name                        custom_name = TEXT-013 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_bank_account_name                 custom_name = TEXT-014 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_bank_account_no                   custom_name = TEXT-015 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_scheduled_payment_date            custom_name = TEXT-016 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_approved_date                     custom_name = TEXT-017 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_settlement_amount                 custom_name = TEXT-018 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_transfer_cost_center_cd           custom_name = TEXT-019 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_expense_type                      custom_name = TEXT-020 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_expense_category_cd               custom_name = TEXT-021 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_expense_details_code              custom_name = TEXT-022 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_product_cd                        custom_name = TEXT-023 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_status                            custom_name = TEXT-024 ) TO lt_column_mapping.
    APPEND VALUE #( column_name = lc_last_updated_date                 custom_name = TEXT-025 ) TO lt_column_mapping.

    IF it_final IS NOT INITIAL.

      lt_final = CORRESPONDING #( it_final ).

      TRY.
          CALL METHOD cl_salv_table=>factory
            IMPORTING
              r_salv_table = lo_alv
            CHANGING
              t_table      = lt_final.
        CATCH cx_salv_msg.
          CLEAR lo_alv.
      ENDTRY.

      IF lo_alv IS NOT INITIAL.

        lo_columns = lo_alv->get_columns( ).
*       loop through column mappings and set headers.
        LOOP AT lt_column_mapping ASSIGNING FIELD-SYMBOL(<lfs_column_mapping>).
          TRY.
*        Get the column object for given column
              lo_column ?= lo_columns->get_column( <lfs_column_mapping>-column_name ).
*          set column header
              lo_column->set_short_text( CONV #( <lfs_column_mapping>-custom_name ) ).
              lo_column->set_medium_text( CONV #( <lfs_column_mapping>-custom_name ) ).
              lo_column->set_long_text( CONV #( <lfs_column_mapping>-custom_name ) ).
            CATCH cx_salv_not_found.
              CLEAR <lfs_column_mapping>.
          ENDTRY.
        ENDLOOP.
        "Set all functions as active
        lo_func = lo_alv->get_functions( ).
        lo_func->set_all( abap_true ).

        lo_alv->display( ).
      ENDIF.
    ENDIF.

  ENDMETHOD.
