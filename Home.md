Welcome to the TClass wiki!
TClass provides a custom exception for your project using a JSON message supplied from a dictionary for consistent custom error naming. 

USAGE:
using (dt = new DataTable())
{
    try
    {
        TExMsg newMsg = new TExMsg();
        sda.Fill(dt);
        if (dt.Rows.Count > 0)
        {
			tclass.Result = TResult.Success;
        }
        else
        {
			tclass.Result = TResult.OnError; tclass.Error = newMsg.TExMsgDic[1];
        }
    }
    catch (Exception Ex)
    {
        tclass.Result = TResult.OnError; tclass.Error = Ex;
    }
}
