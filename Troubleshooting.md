# Troubleshooting

Solutions to common issues with Vessel.

## Connection Issues

### "Cannot connect to Ollama"

**Symptoms:**
- No models appear in the list
- Chat shows connection error
- Model browser is empty

**Solutions:**

1. **Check Ollama is running:**
   ```bash
   ollama list
   ```
   If this fails, start Ollama:
   ```bash
   ollama serve
   ```

2. **Check Ollama is listening on all interfaces:**
   ```bash
   # Check what Ollama is listening on
   curl http://localhost:11434/api/tags
   ```

   If using Docker, Ollama must bind to `0.0.0.0`:
   ```bash
   OLLAMA_HOST=0.0.0.0 ollama serve
   ```

3. **Check firewall settings:**
   - Ensure port 11434 is open
   - Check Docker network connectivity

4. **Verify environment variables:**
   ```bash
   # In docker-compose.yml or .env
   OLLAMA_API_URL=http://host.docker.internal:11434  # Docker on Mac/Windows
   OLLAMA_API_URL=http://172.17.0.1:11434           # Docker on Linux
   ```

### "Backend unavailable"

**Symptoms:**
- Web search doesn't work
- URL fetching fails
- Python tools fail

**Solutions:**

1. **Check backend is running:**
   ```bash
   curl http://localhost:9090/health
   ```

2. **Check Docker containers:**
   ```bash
   docker compose ps
   docker compose logs backend
   ```

3. **Restart services:**
   ```bash
   docker compose restart
   ```

---

## Model Issues

### Models not appearing

**Symptoms:**
- Model selector is empty
- "No models found" message

**Solutions:**

1. **Pull at least one model:**
   ```bash
   ollama pull llama3.2
   ```

2. **Refresh the model list:**
   - Click the refresh button in the header
   - Or reload the page

3. **Check Ollama connection (see above)**

### Model not generating responses

**Symptoms:**
- Spinner spins forever
- No response appears
- Response is empty

**Solutions:**

1. **Check model is loaded:**
   ```bash
   ollama ps
   ```

2. **Try a simpler prompt:**
   - Some prompts may confuse certain models
   - Test with "Hello" first

3. **Check available memory:**
   - Large models need significant RAM/VRAM
   - Try a smaller quantization (e.g., `:q4_0` variant)

4. **Restart Ollama:**
   ```bash
   systemctl restart ollama  # Linux with systemd
   # or
   pkill ollama && ollama serve
   ```

### Custom model creation fails

**Symptoms:**
- Error during model creation
- Model doesn't appear after creation

**Solutions:**

1. **Check base model exists:**
   ```bash
   ollama list
   ```

2. **Use valid model name:**
   - Lowercase letters, numbers, hyphens only
   - No spaces or special characters

3. **Check Ollama logs:**
   ```bash
   journalctl -u ollama -f  # Linux with systemd
   ```

---

## Tool Issues

### Tools not being invoked

**Symptoms:**
- Model ignores tool capabilities
- No tool calls appear in response

**Solutions:**

1. **Verify tools are enabled:**
   - Go to Tools page
   - Check global toggle is ON
   - Check individual tools are enabled

2. **Use a compatible model:**
   - Not all models support function calling
   - Try: `llama3.2`, `mistral`, `qwen2.5`

3. **Be explicit in prompts:**
   ```
   "Search the web for..." instead of "What's the latest..."
   ```

4. **Check model capabilities:**
   - Models page shows capability badges
   - Look for "Tools" badge

### Web search returns no results

**Solutions:**

1. **Check internet connection**

2. **Try simpler query:**
   - Remove special characters
   - Use common terms

3. **Check backend is running:**
   ```bash
   curl http://localhost:9090/health
   ```

### Python tools fail

**Symptoms:**
- "Execution failed" error
- Timeout errors

**Solutions:**

1. **Check Python is installed on server:**
   ```bash
   docker compose exec backend python3 --version
   ```

2. **Check syntax:**
   - Use the Test panel before saving
   - Look for Python syntax errors

3. **Check dependencies:**
   - Only standard library is available by default
   - Install packages in the Docker image if needed

4. **Check timeout:**
   - Default is 30 seconds
   - Increase if needed (max 60)

---

## UI Issues

### Chat not loading

**Solutions:**

1. **Clear browser cache:**
   - Hard refresh: Ctrl+Shift+R (Cmd+Shift+R on Mac)

2. **Check IndexedDB:**
   - Open DevTools > Application > IndexedDB
   - Delete the Vessel database if corrupted
   - Refresh page

3. **Try incognito/private window**

### Styling looks broken

**Solutions:**

1. **Hard refresh:**
   - Ctrl+Shift+R (Cmd+Shift+R on Mac)

2. **Clear browser cache**

3. **Check for ad blockers:**
   - Some blockers interfere with CSS loading

### Dark/Light mode not switching

**Solutions:**

1. **Check system preference:**
   - Vessel follows system theme by default

2. **Toggle manually:**
   - Click the theme button in header

3. **Check browser compatibility:**
   - Requires modern browser with `prefers-color-scheme` support

---

## Performance Issues

### Slow responses

**Solutions:**

1. **Use smaller model:**
   - 7B models are faster than 70B
   - Quantized models (Q4) are faster than full precision

2. **Check system resources:**
   ```bash
   htop  # CPU/RAM usage
   nvidia-smi  # GPU usage (if applicable)
   ```

3. **Close other applications:**
   - LLMs are memory-intensive

4. **Reduce context:**
   - Clear chat history if very long
   - Use shorter system prompts

### UI feels laggy

**Solutions:**

1. **Reduce message history:**
   - Long conversations with many messages can slow rendering

2. **Disable syntax highlighting for very long code blocks:**
   - This is computationally expensive

3. **Check browser extensions:**
   - Some extensions interfere with performance

---

## Data Issues

### Chat history lost

**Causes:**
- Browser data cleared
- Different browser/profile used
- IndexedDB corrupted

**Prevention:**
- Data is stored locally in IndexedDB
- No automatic cloud backup

**Recovery:**
- If backend sync was configured, data may be recoverable from SQLite:
  ```bash
  sqlite3 backend/vessel.db "SELECT * FROM chats"
  ```

### Settings reset

**Solutions:**

1. **Check localStorage:**
   - Settings stored in browser localStorage
   - Clearing browser data removes settings

2. **Check correct URL:**
   - `localhost:7842` vs `127.0.0.1:7842` are different origins

---

## Docker Issues

### Container won't start

**Solutions:**

1. **Check logs:**
   ```bash
   docker compose logs
   docker compose logs frontend
   docker compose logs backend
   ```

2. **Check port conflicts:**
   ```bash
   lsof -i :7842
   lsof -i :9090
   ```

3. **Rebuild containers:**
   ```bash
   docker compose down
   docker compose build --no-cache
   docker compose up -d
   ```

### Container can't reach Ollama

**Solutions:**

1. **On Linux:**
   ```yaml
   # docker-compose.yml
   environment:
     - OLLAMA_API_URL=http://172.17.0.1:11434
   ```
   Or use host network:
   ```yaml
   network_mode: host
   ```

2. **On Mac/Windows:**
   ```yaml
   environment:
     - OLLAMA_API_URL=http://host.docker.internal:11434
   ```

3. **Check Ollama binding:**
   Ollama must listen on `0.0.0.0`, not just `127.0.0.1`

---

## Getting Help

If you can't resolve an issue:

1. **Check existing issues:**
   https://github.com/VikingOwl91/vessel/issues

2. **Gather information:**
   - Browser console errors (F12 > Console)
   - Docker logs (`docker compose logs`)
   - Ollama version (`ollama --version`)
   - Browser and OS version

3. **Open an issue:**
   - Use the bug report template
   - Include reproduction steps
   - Attach relevant logs

---

## FAQ

### Can I use Vessel with a remote Ollama server?

Yes! Set the `OLLAMA_API_URL` environment variable to point to your remote server:
```yaml
environment:
  - OLLAMA_API_URL=http://192.168.1.100:11434
```

### Is my data sent to any external servers?

No. All data stays local:
- Chats stored in IndexedDB (browser)
- Backend uses local SQLite
- Ollama runs locally

The only external connections are:
- Web search (DuckDuckGo, when used)
- URL fetching (when requested)
- ollama.com (for model registry sync)

### Can multiple users share one Vessel instance?

Currently no. Vessel is designed for single-user, local use. All users would share the same chat history and settings.

### How do I backup my data?

**Chats and settings (browser):**
- Export from browser DevTools > Application > IndexedDB

**Backend data:**
```bash
cp backend/vessel.db backup/vessel.db
```

### How do I reset everything?

1. **Clear browser data** for the Vessel origin
2. **Remove Docker volumes:**
   ```bash
   docker compose down -v
   ```
3. **Restart:**
   ```bash
   docker compose up -d
   ```
